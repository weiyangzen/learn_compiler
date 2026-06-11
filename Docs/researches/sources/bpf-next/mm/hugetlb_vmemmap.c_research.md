# Research: sources/bpf-next/mm/hugetlb_vmemmap.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/hugetlb_vmemmap.c`
Implements HugeTLB Vmemmap Optimization (HVO): remaps most `struct page` metadata for a hugetlb folio onto shared pages, then frees the redundant backing pages. Core pieces are `struct vmemmap_remap_walk`, `vmemmap_remap_range()`, split/remap helpers, and the public optimize/restore entry points for single folios, folio lists, and bootmem folios.

Key dependencies are kernel page-table walking (`walk_kernel_page_table_range`), `init_mm`, TLB flushing, sparsemem/bootmem helpers, and folio/zone metadata. Integration role is in hugetlb lifecycle management: split PMD mappings first, remap head/tail vmemmap entries, batch TLB flushes with `VMEMMAP_*_NO_TLB_FLUSH`, and fall back/rollback on partial failure via `vmemmap_restore_pte()`.

Main risks are subtle ordering and metadata-consistency bugs: writes are ordered with `smp_wmb()`, boot-time pre-HVO has strict alignment/zone constraints, and partial remap failures require restoring original PTEs from the saved page list. Study notes: follow the optimize/restore symmetry, the cached per-zone tail page from `vmemmap_get_tail()`, and how `folio_set_hugetlb_vmemmap_optimized()` is set before deferred TLB flushes to keep old/new metadata views coherent.
