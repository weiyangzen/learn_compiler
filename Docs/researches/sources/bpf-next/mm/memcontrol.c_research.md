# Research: sources/bpf-next/mm/memcontrol.c

Source group: `group-004006-b68de7ade546`
Grouped report: `Docs/researches/groups/group-004006-b68de7ade546_research.md`

## `sources/bpf-next/mm/memcontrol.c`
- Purpose: core memory-cgroup controller implementation. This file wires `memory_cgrp_subsys` into cgroup lifecycle, charges/uncharges page and kernel memory, maintains per-memcg/per-node stats, enforces `memory.high`/`memory.max`/swap limits, exposes cgroupfs files, and coordinates reclaim/OOM behavior.
- Important symbols/configuration:
  - Global state: `memory_cgrp_subsys`, `root_mem_cgroup`, per-CPU `int_active_memcg`, boot params `cgroup_memory_nosocket`, `cgroup_memory_nokmem`, `cgroup_memory_nobpf`.
  - Object accounting: `struct obj_cgroup`, `obj_cgroup_alloc/release`, `current_obj_cgroup()`, slab hooks `__memcg_slab_post_alloc_hook()` / `__memcg_slab_free_hook()`, page kmem hooks `__memcg_kmem_charge_page()` / `__memcg_kmem_uncharge_page()`.
  - Stats: `memcg_node_stat_items[]`, `memcg_stat_items[]`, `memcg_vm_event_stat[]`, `memcg_rstat_updated()`, `mem_cgroup_flush_stats()`, `mem_cgroup_css_rstat_flush()`, `memory_stat_format()`.
  - Charge/reclaim paths: `try_charge_memcg()`, `reclaim_high()`, `__mem_cgroup_handle_over_high()`, `mem_cgroup_oom()`, `mem_cgroup_out_of_memory()`.
  - Lifecycle: `mem_cgroup_css_alloc/online/offline/released/free/reset`, `mem_cgroup_alloc()`, `mem_cgroup_free()`, `mem_cgroup_init()`.
  - User-visible knobs: `memory_files[]`, plus `swap_files[]` and `zswap_files[]` under `CONFIG_SWAP`/`CONFIG_ZSWAP`.
- Dependencies/integration:
  - Deeply coupled to cgroup core (`css_*`, `cgroup_file_notify`, `cftype`), page counters, reclaim/vmscan, swap accounting, folio/LRU/lruvec state, vmpressure/psi, socket accounting, writeback (`CONFIG_CGROUP_WRITEBACK`), zswap, hugetlb, and memcg v1 compatibility helpers (`memcontrol-v1.h`).
  - Acts as the integration hub between page/folio ownership (`folio->memcg_data`, objcg), per-node reclaim structures, and cgroupfs ABI.
- Risks:
  - Heavy concurrency: RCU, per-CPU stocks, local locks, delayed work, refcounts, and cgroup offlining/reparenting all interact; bugs here would likely surface as leaks, stale accounting, or use-after-free.
  - v1/v2 split is pervasive (`CONFIG_MEMCG_V1`, `cgroup_subsys_on_dfl()`), so behavior depends strongly on hierarchy mode.
  - Stats are intentionally approximate between flushes; readers only get precise values after explicit/forced flushes.
  - High-limit throttling and OOM handling are subtle and may trade strictness for forward progress.
- Study notes:
  - Read around `try_charge_memcg()`, `__mem_cgroup_handle_over_high()`, and the slab/object stock helpers to understand the fast path.
  - `memory_files[]` is the clearest map of the cgroup v2 ABI implemented here.
  - The file is a good reference for Linux’s modern folio-based memcg accounting plus legacy compatibility shims.
