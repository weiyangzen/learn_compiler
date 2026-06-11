# Research: sources/bpf-next/mm/vmscan.c

Source group: `group-004022-8c0cb025919b`
Grouped report: `Docs/researches/groups/group-004022-8c0cb025919b_research.md`

## `sources/bpf-next/mm/vmscan.c`
Core Linux VM reclaim implementation. This file drives direct reclaim, background reclaim (`kswapd`), memcg reclaim, NUMA node reclaim, and the multigenerational LRU (MGLRU) path. It owns the main reclaim control structure `struct scan_control`, page/folio isolation and reclaim loops, reclaim throttling, writeback interaction, demotion to lower memory tiers, and the control/debug interfaces for reclaim tuning.

Important symbols and configuration:
- `struct scan_control`: central reclaim context carrying reclaim target, memcg scope, swappiness, reclaim permissions (`may_writepage`, `may_unmap`, `may_swap`), reclaim accounting, and mode flags like proactive reclaim, demotion disable, hibernation, and memcg-low handling.
- Legacy LRU reclaim path: `shrink_folio_list()`, `shrink_inactive_list()`, `shrink_active_list()`, `shrink_lruvec()`, `shrink_node()`, `do_try_to_free_pages()`, `try_to_free_pages()`.
- Background reclaim: `kswapd()`, `balance_pgdat()`, `wakeup_kswapd()`, `kswapd_try_to_sleep()`, `kswapd_try_clear_hopeless()`.
- Memcg reclaim: `cgroup_reclaim()`, `root_reclaim()`, `try_to_free_mem_cgroup_pages()`, `mem_cgroup_shrink_node()`, plus memcg protection handling in `apply_proportional_protection()` and `shrink_node_memcgs()`.
- NUMA/demotion: `can_demote()`, `demote_folio_list()`, `alloc_demote_folio()`, `node_reclaim()` and `__node_reclaim()` under `CONFIG_NUMA`.
- MGLRU under `CONFIG_LRU_GEN`: aging (`try_to_inc_max_seq()`, `walk_mm()`), eviction (`evict_folios()`), memcg generation rotation, PID-like refault controller (`ctrl_pos`, `positive_ctrl_err()`), sysfs/debugfs interfaces (`lru_gen_min_ttl`, `enabled`, `lru_gen_seq_*`).
- Tunables and interfaces visible here: global `vm_swappiness`, sysctl table `vmscan_sysctl_table`, sysfs `lru_gen` group, debugfs `lru_gen`/`lru_gen_full`, NUMA node `reclaim` attribute, proactive reclaim parser `user_proactive_reclaim()`.

Dependencies and integration role:
- Heavy integration with MM internals: folios/LRU state, page tables, rmap/unmap, swap, shmem, writeback, slab shrinkers, compaction, OOM, PSI/vmpressure, memcg, cpusets, NUMA tiering, tracepoints (`trace/events/vmscan.h`), and architecture hooks like TLB flush and accessed-bit support.
- This file sits on the allocation slow path and reclaim background path. Allocators enter via `try_to_free_pages()`, memcg limits via `try_to_free_mem_cgroup_pages()`, kswapd via `kswapd()`, and explicit operator controls via sysctl/sysfs/debugfs.

Key behaviors worth studying:
- Dirty/writeback handling is deliberately conservative: file-backed dirty pages are usually activated and deferred to writeback; anonymous/shmem/swap-backed pages may be written directly from reclaim.
- Reclaim distinguishes activation/keep/reclaim through `folio_check_references()` and integrates executable-file bias, lazyfree handling, DMA pin checks, and swap allocation fallback for large folios.
- MGLRU adds a separate aging/eviction model based on generations, refault feedback, Bloom filters over PMD/PTE walk targets, and mm list iteration across memcgs/nodes.
- Proportional memcg protection (`memory.low`/`memory.min`) is encoded directly in scan reduction rather than pure skip/no-skip behavior.
- Direct reclaim, kswapd reclaim, and proactive reclaim share much of the machinery but differ in accounting, throttling, wakeup, and abort conditions.

Risks and sharp edges:
- Extremely concurrency-sensitive: many paths depend on correct lock/refcount order (`folio_trylock`, `folio_ref_freeze`, `lru_lock`, mapping locks, PTL, RCU, memcg iteration). Small logic changes can cause reclaim corruption, livelock, or lost dirty data.
- Reclaim/writeback interactions are subtle: `PAGE_KEEP`/`PAGE_ACTIVATE`/`PAGE_SUCCESS`, reclaim flag reuse, synchronous write error propagation, and cgroup-v1 throttling behavior are easy regression points.
- Large folio and THP handling is complex: splitting, swap fallback, PMD synchronization, partial mappings, and demotion all affect accounting and reclaimability.
- MGLRU has dual-mode complexity: code must remain valid both when `CONFIG_LRU_GEN` is off and during `lru_gen_switching()`, with explicit state migration between traditional LRUs and generation lists.
- Several heuristics are explicitly approximate (`skip_throttle_noprogress()`, pressure balance, cache trim mode, min TTL reclaimability), so behavior changes may be performance regressions rather than obvious correctness bugs.

Study notes:
- Read this file in layers: `scan_control` and reclaim entry points first, then `shrink_folio_list()` as the reclaim core, then `shrink_lruvec()/shrink_node()/do_try_to_free_pages()`, then `kswapd`, then MGLRU sections.
- For MGLRU, focus on generation sequencing (`min_seq`/`max_seq`), `walk_update_folio()`, `try_to_inc_max_seq()`, `evict_folios()`, and memcg rotation; those are the core state transitions.
- Tracepoints are abundant and important for runtime understanding; many reclaim decisions here are intended to be diagnosed via `trace_mm_vmscan_*`.
