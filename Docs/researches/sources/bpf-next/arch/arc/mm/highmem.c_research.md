# Research: sources/bpf-next/arch/arc/mm/highmem.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/mm/highmem.c`
Purpose: ARC highmem bootstrap for permanent `pkmap` and temporary/fixmap page-table allocation. Important symbols are `alloc_kmap_pgtable` and `kmap_init`, plus compile-time checks on `LAST_PKMAP`, `FIX_KMAP_SLOTS`, and address-space layout. Dependencies are memblock early allocation, kernel page-table population helpers, and architecture constants from processor/pgalloc headers. Integration role: establishes the page tables backing ARC highmem mapping APIs before normal MM operation. Risk/study note: comments document ARC-specific virtual-space sharing between vmalloc and kmap, so address-space pressure and page-table-size assumptions are key design constraints.
