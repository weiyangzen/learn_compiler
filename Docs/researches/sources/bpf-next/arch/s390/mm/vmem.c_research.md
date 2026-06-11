# Research: sources/bpf-next/arch/s390/mm/vmem.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/vmem.c`
- Purpose: manage kernel virtual mappings for direct map, `vmemmap`, and ad hoc 4K mappings on s390, including hotplug add/remove and table allocation/free.
- Important symbols: `vmem_crst_alloc()`, `vmem_pte_alloc()`, `modify_pagetable()` and subordinate table modifiers, `vmem_add_mapping()/vmem_remove_mapping()`, `vmemmap_populate()/free()`, `vmem_get_alloc_pte()`, `vmem_map_4k_page()`, `vmem_map_init()`.
- Dependencies/config: pageattr split helpers, hotplug `vmem_altmap`, EDAT1/EDAT2 for large direct-map/vmemmap leafs, debug pagealloc, KASAN range checks.
- Integration role: foundational mapping layer used by memory init, hotplug, DCSS/extmem, and special mapping helpers.
- Risks: add/remove paths try partial rollback on failure and must keep page-table freeing balanced. Sub-PMD `PAGE_UNUSED` tracking for `vmemmap` optimization is stateful and easy to misunderstand.
- Study notes: direct map can use 1M/2G leafs when hardware and debug settings allow. `vmem_map_init()` hardens kernel text/rodata and conditionally keeps prefix page executable on systems without BEAR.
