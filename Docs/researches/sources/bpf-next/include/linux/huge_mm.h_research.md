# Research: sources/bpf-next/include/linux/huge_mm.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/huge_mm.h`
Purpose: primary THP/large-folio MM interface for anonymous/file/DAX huge mappings, split/collapse helpers, huge zero folio access, and THP sysfs/stat plumbing. Important symbols: `do_huge_pmd_*`, `vmf_insert_*`, `thp_vma_allowable_orders()`, `vma_thp_disabled()`, split helpers (`folio_split*`, `split_huge_pmd/pud`), size/order macros (`HPAGE_*`, `THP_ORDERS_*`), and per-CPU `mthp_stats`; most behavior is gated by `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, `CONFIG_PGTABLE_HAS_HUGE_LEAVES`, `CONFIG_SYSFS`, `CONFIG_MEMCG`. Dependencies/integration: sits on core MM types (`mm_types.h`, VMA/folio/page-table helpers, sysfs `kobject`), and exposes the contract other MM code uses for faults, madvise, migration, collapse, zap, and split paths. Risks/study notes: heavy compile-time stubbing means callers must tolerate no-THP builds; alignment/order filtering in `thp_vma_suitable_*()` is central to correctness; locking comments around `pmd_is_huge()` and `pmd/pud_trans_huge_lock()` matter because many checks are explicitly racy unless revalidated under page-table locks.
