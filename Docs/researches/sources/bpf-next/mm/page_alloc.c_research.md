# Research: sources/bpf-next/mm/page_alloc.c

Source group: `group-004013-a61a5a544070`
Grouped report: `Docs/researches/groups/group-004013-a61a5a544070_research.md`

## `sources/bpf-next/mm/page_alloc.c`

Purpose: core buddy allocator and per-CPU page-cache implementation for physical page allocation/free, watermark enforcement, migratetype handling, zonelist fallback, memory hotplug, contiguous allocation, and allocator-facing sysctl tuning.

Important symbols/configuration:
- `fpi_t` and flags `FPI_SKIP_REPORT_NOTIFY`, `FPI_TO_TAIL`, `FPI_TRYLOCK` steer free-path behavior.
- PCP locking macros `pcp_spin_trylock`, `pcp_spin_unlock`, `pcpu_task_pin` abstract RT vs non-RT CPU pinning.
- Global allocator knobs include `min_free_kbytes`, `watermark_boost_factor`, `watermark_scale_factor`, `defrag_mode`, `percpu_pagelist_high_fraction`, `sysctl_lowmem_reserve_ratio[]`.
- Pageblock metadata helpers `get_pfnblock_migratetype`, `set_pageblock_migratetype`, `set_pfnblock_bit`, `clear_pfnblock_bit` are central to compaction, CMA, and isolation.
- Free/alloc core paths are `__free_pages_prepare` -> `free_one_page`/`__free_one_page` and `rmqueue`/`get_page_from_freelist` -> `prep_new_page`.
- Slowpath orchestration lives in `__alloc_pages_slowpath`, combining reclaim, compaction, OOM, cpuset/zonelist retry logic, and reserve handling.
- Feature-heavy conditionals: `CONFIG_COMPACTION`, `CONFIG_CMA`, `CONFIG_MEMORY_ISOLATION`, `CONFIG_NUMA`, `CONFIG_DEFERRED_STRUCT_PAGE_INIT`, `CONFIG_UNACCEPTED_MEMORY`, `CONFIG_MEM_ALLOC_PROFILING`, `CONFIG_CONTIG_ALLOC`, `CONFIG_PREEMPT_RT`.

Dependencies/integration:
- Tied deeply to `struct zone`, `struct page`, zonelists, NUMA topology, reclaim (`try_to_free_pages`), compaction (`try_to_compact_pages`), memcg charging, page owner/tagging, KASAN/KMSAN, page reporting, khugepaged, and memory hotplug/offline.
- Exports generic alloc/free APIs: `__alloc_pages_noprof`, `__free_pages`, `get_free_pages_noprof`, `alloc_pages_exact_noprof`, contiguous alloc/free helpers, and nolock allocator entrypoints.
- Sysctl table `page_alloc_sysctl_table` wires allocator tuning into `/proc/sys/vm/*`.

Risks:
- Concurrency is subtle: many lockless or trylock paths rely on precise ordering (`READ_ONCE`, `try_cmpxchg`, seqcount for zonelist rebuilds, RCU-like retry patterns).
- Fragmentation policy is spread across migratetype fallback, watermark boosting, pageblock claiming, and HIGHATOMIC reservation; regressions here can be correctness-neutral but performance-fragility-heavy.
- Free-path validation is extensive; misuse of order, compound state, or page flags easily trips `bad_page()` and taints kernel.
- `ALLOC_TRYLOCK`/nolock paths intentionally sacrifice success rate for reentrancy safety; callers must tolerate `NULL`.
- Contiguous allocation logic temporarily isolates/migrates/freezes ranges and is sensitive to HugeTLB, hotplug, and pageblock alignment.

Study notes:
- Read in layers: pageblock metadata, buddy free/merge, buddy allocation/split, PCP fastpaths, zonelist/watermark selection, then slowpath reclaim/compaction.
- `__free_one_page`, `__rmqueue`, `get_page_from_freelist`, and `__alloc_pages_slowpath` are the main control-flow anchors.
- The file mixes policy and mechanism; sysctls and config gates materially change behavior, so static reading should track those branches explicitly.
