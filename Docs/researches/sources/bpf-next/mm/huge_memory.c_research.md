# Research: sources/bpf-next/mm/huge_memory.c

Source group: `group-003999-d81760a2aa30`
Grouped report: `Docs/researches/groups/group-003999-d81760a2aa30_research.md`

## `sources/bpf-next/mm/huge_memory.c`

Purpose: core transparent huge page (THP) memory-management implementation for the kernel MM subsystem. The visible portion handles THP policy/configuration, huge zero folio lifecycle, THP fault/install/copy/move/protection-change paths at PMD/PUD granularity, folio splitting/deferred splitting, migration entry conversion, and debug/sysfs surfaces.

Important symbols/configuration:
- `transparent_hugepage_flags` is the global THP policy bitset; boot params `transparent_hugepage=` and `thp_anon=` plus sysfs `enabled`, `defrag`, `use_zero_page`, `shrink_underused` mutate it.
- `huge_zero_folio`, `huge_zero_refcount`, `mm_get_huge_zero_folio()`, `mm_put_huge_zero_folio()` manage the shared PMD-sized zero folio, with optional persistence via `CONFIG_PERSISTENT_HUGE_ZERO_FOLIO`.
- `huge_anon_orders_always/madvise/inherit` track allowed anonymous THP orders; `__thp_vma_allowable_orders()` is the main per-VMA eligibility filter, combining VMA type, DAX/special mappings, shmem policy, alignment, global flags, and anon/file rules.
- Sysfs initialization builds `/sys/kernel/mm/transparent_hugepage` plus per-size `hugepages-%lukB` kobjects via `thpsize_create()`, exposing per-order enablement and per-CPU `mthp_stats`.
- Shrinkers: `deferred_split_shrinker` reclaims deferred/underused THPs; `huge_zero_folio_shrinker` frees the zero folio when only the shrinker ref remains.
- Heavy config gating shapes behavior: `CONFIG_SYSFS`, `CONFIG_SHMEM`, `CONFIG_MEMCG`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, `CONFIG_DEBUG_FS`, `CONFIG_USERFAULTFD`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`, `CONFIG_READ_ONLY_THP_FOR_FS`.

Dependencies:
- Deeply tied to MM core types and helpers from `linux/mm.h`, `rmap.h`, `swap*.h`, `memcg`, `pagewalk`, `mmu_notifier`, `khugepaged`, and arch TLB/page-table ops from `asm/tlb.h`.
- Uses folio APIs throughout instead of raw `struct page` where possible; page-table install/update flows depend on `set_pmd_at()`, `pmdp_*`, `pgtable_trans_huge_*`, `update_mmu_cache_*`.
- Integrates with memcg via per-memcg deferred split queues and shrinker bits, with khugepaged for collapse/scanning, and with userfaultfd/MMU notifiers for fault and remap correctness.

Integration role:
- `hugepage_init()` is a `subsys_initcall`; it validates THP support, sets up sysfs, starts `khugepaged`, and registers shrinkers.
- Fault handlers (`do_huge_pmd_anonymous_page()`, `do_huge_pmd_wp_page()`, `do_huge_pmd_numa_page()`, `do_huge_pmd_device_private()`) sit directly in the page-fault path.
- Mapping helpers (`vmf_insert_pfn_pmd/pud`, `vmf_insert_folio_pmd/pud`, `thp_get_unmapped_area*`) are export points for other subsystems/filesystems/drivers that need huge mappings.
- Split/copy/move/change/zap helpers are part of fork, mremap, migration, reclaim, MADV, NUMA balancing, and teardown flows.

Key behavior/risk points:
- Concurrency is the main complexity: many paths combine PT locks, folio locks, RCU, anon_vma locks, memcg queue locks, MMU notifier ranges, and refcount freezing. Subtle ordering bugs here would cause stale mappings, refcount leaks, or data corruption.
- PMD/PUD split logic is carefully structured to avoid simultaneous huge and small TLB entries for the same VA; comments note hardware erratum sensitivity.
- Huge zero folio handling is shared-state heavy; incorrect refcount transitions or shrinker races would be catastrophic, hence `BUG_ON` checks.
- File THP support is intentionally restricted (`file_thp_enabled()`, `mapping_large_folio_support()`); the code distinguishes true large-folio-capable mappings from khugepaged-created THPs and rejects unsupported split modes.
- Anonymous THP splitability has special constraints: order-1 anon folios are unsupported because deferred-split metadata storage depends on subpage layout.
- Deferred split shrinker can split partially mapped or “underused” THPs, but must requeue on lock contention; this is correctness-sensitive and also affects memory fragmentation/performance tradeoffs.
- Debugfs `split_huge_pages` is powerful and intentionally privileged; it can target all THPs, a PID VA range, or a file offset range, useful for testing ABI-relevant split behavior.

Study notes:
- Read this file as several subsystems: policy/sysfs, fault-time install, page-table mutation helpers, split/deferred-split machinery, and migration support.
- The core invariants are around when a huge mapping is considered present vs softleaf/migration/device-private, when deposited PTE tables exist, and when rmap/mm counters must be adjusted.
- The folio split path (`__folio_split()` / `__folio_freeze_and_split_unmapped()` / `__split_unmapped_folio()`) is the densest logic in the excerpt; follow refcount freezing, xarray updates, LRU handling, and remap steps in order.
- Many helpers are architecture-conditional or policy-conditional; when studying call chains, keep `CONFIG_*` gates in mind because behavior changes materially across builds.
