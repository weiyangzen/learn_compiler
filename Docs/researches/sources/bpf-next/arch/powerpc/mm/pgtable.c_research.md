# Research: sources/bpf-next/arch/powerpc/mm/pgtable.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/pgtable.c`
Common page-table manipulation code across PowerPC. It defines `swapper_pg_dir`, filters executable PTEs through cache-coherency rules (`set_pte_filter()`, `set_access_flags_filter()`), provides `set_ptes()`, `set_pte_at_unchecked()`, `ptep_set_access_flags()`, hugepage setters, `unmap_kernel_page()`, and helpers like `__find_linux_pte()` and `vmalloc_to_phys()`. It also exports the `protection_map` translating VMA flags to pgprot values.

Dependencies include page-table check, hugetlb support, cache flush helpers, radix/hash feature tests, and PPC-specific PTE layout knowledge. Integration role is central common MMU code shared by hash, radix, and nohash implementations. Risks: executable-permission filtering is subtle and fault-context-dependent, 8xx hugepage support has special PMD coupling constraints, and `__find_linux_pte()` intentionally returns unstable pointers that callers must revalidate.
