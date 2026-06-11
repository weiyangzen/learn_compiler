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

## `sources/bpf-next/mm/page_counter.c`

Purpose: lockless hierarchical page accounting and limits, primarily for cgroup-style memory accounting with optional protection semantics.

Important symbols/configuration:
- Core counters are updated through `page_counter_charge`, `page_counter_try_charge`, `page_counter_uncharge`, and `page_counter_cancel`.
- Limit mutation is serialized by caller via `page_counter_set_max`; it uses `xchg()` plus reread/retry to stay coherent with concurrent speculative charging.
- Protection support is gated by `protection_support` and propagated through `propagate_protected_usage`.
- `page_counter_set_min` and `page_counter_set_low` update configured protected budgets; effective protected usage rolls into parent `children_min_usage` and `children_low_usage`.
- Watermarks `local_watermark` and `watermark` are updated opportunistically on charge.
- `page_counter_memparse` parses human-readable limits with `"max"` support and clamps to `PAGE_COUNTER_MAX`.
- `page_counter_calculate_protection` and `effective_protection` are built only when `CONFIG_MEMCG` or `CONFIG_CGROUP_DMEM` is enabled.

Dependencies/integration:
- Depends on `struct page_counter` hierarchy semantics from `linux/page_counter.h`, atomic ops, scheduler reschedule points, and page-size conversions.
- Designed for callers that serialize configuration updates but allow concurrent charge/uncharge on hot paths.
- Protection calculations are explicitly tied to parent/child tree state and sibling protected usage aggregates.

Risks:
- Accounting is intentionally approximate in watermarks and `failcnt`; readers should not treat them as exact.
- `page_counter_try_charge` speculatively increments then rolls back on limit breach; small temporary overshoot/race effects are expected by design.
- Effective protection is stateful and top-down only; calling `page_counter_calculate_protection` out of traversal order can produce stale or misleading results.
- Underflow protection in `page_counter_cancel` warns and forcibly resets usage to zero, masking follow-on corruption but signaling broken callers.

Study notes:
- Separate three concerns: raw hierarchical usage accounting, hard max enforcement, and min/low protection propagation.
- `effective_protection()` encodes the key reclaim policy: overcommit distributes by utilized protection, undercommit allows unused parent budget to float by unprotected usage when recursive protection is enabled.

## `sources/bpf-next/mm/page_ext.c`

Purpose: optional per-page extension storage layer that lets subsystems attach metadata to pages without enlarging `struct page`.

Important symbols/configuration:
- `page_ext_ops[]` registers clients such as page owner, idle tracking, alloc tagging, page-table check, and IOMMU debug pagealloc.
- `invoke_need_callbacks()` decides whether page-ext memory is needed at all and assigns per-client offsets into each `struct page_ext` record.
- `page_ext_size` is the computed bytes per page; `total_usage` tracks total allocated backing memory.
- Lookup API is `page_ext_lookup`, `page_ext_get`, `page_ext_from_phys`, `page_ext_put`.
- Flatmem path stores `pgdat->node_page_ext`; sparsemem path stores per-section encoded bases in `mem_section->page_ext`.
- Sparsemem uses `PAGE_EXT_INVALID` plus RCU and hotplug notifier `page_ext_callback` to safely invalidate/free metadata on memory offline.

Dependencies/integration:
- Relies on memory-model-specific infrastructure: `CONFIG_SPARSEMEM` vs flatmem, `memblock`, `vmalloc`, hotplug notifiers, `pfn_valid`, `pfn_to_online_page`, and RCU.
- Clients consume offsets published through `struct page_ext_operations`; initialization callbacks run after allocation.
- Early boot behavior is influenced by `early_page_ext` boot param and `CONFIG_MEM_ALLOC_PROFILING_DEBUG`.

Risks:
- Availability is conditional: callers must handle `NULL` from lookup/get even for valid pages, especially during early boot and hotplug transitions.
- Sparsemem stores offset-adjusted pointers rather than raw allocation bases; freeing/invalidation paths are easy to misread without following the base arithmetic.
- Hot-remove safety depends on the three-step invalidate, `synchronize_rcu()`, then free sequence.
- Memory overhead can be large because allocation is effectively per-page across nodes/sections once any enabled client requests it.

Study notes:
- The file is mostly infrastructure plumbing; the key mental model is “compute one shared extension layout, allocate backing storage per node/section, expose RCU-protected lookup.”
- Compare flatmem and sparsemem lookup/allocation paths; that split explains most of the complexity.

## `sources/bpf-next/mm/page_frag_cache.c`

Purpose: small fragment allocator that carves multiple refcounted suballocations from an order-0 or higher-order page, mainly for networking buffers.

Important symbols/configuration:
- `encoded_page_create` packs base virtual address, allocation order, and `pfmemalloc` state into `page_frag_cache::encoded_page`.
- `__page_frag_cache_refill` tries a higher-order allocation first when `PAGE_SIZE < PAGE_FRAG_CACHE_MAX_SIZE`, with restrained GFP flags, then falls back to order-0.
- Allocation API is `__page_frag_alloc_align`; free/drain APIs are `page_frag_free`, `page_frag_cache_drain`, `__page_frag_cache_drain`.
- The cache tracks `pagecnt_bias` and `offset` rather than refcounting each fragment individually at allocation time.

Dependencies/integration:
- Built on the page allocator (`__alloc_pages`, `free_frozen_pages`), page refcounting, NUMA local memory selection (`numa_mem_id()`), and compound-order awareness.
- Intended for networking consumers needing cheap aligned subpage allocations from shared backing pages.

Risks:
- Fragment accounting is nontrivial: `pagecnt_bias` must stay consistent with page refcount manipulations, or pages can leak or free prematurely.
- Large fragment requests can fail even when the cache holds a smaller page; the code deliberately returns `NULL` instead of discarding the cached page under pressure.
- `pfmemalloc` pages are explicitly not recycled in the cache after exhaustion; they are freed and replaced to avoid inappropriate reuse.

Study notes:
- The main trick is the encoded-page word plus bias-based refcount amortization.
- Read `__page_frag_alloc_align` carefully: refill, ref bump, wraparound to a new page, and final fragment carve are all in one path.
