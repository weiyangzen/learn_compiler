# Research: sources/bpf-next/arch/arm/mm/mmu.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/mmu.c`
Purpose: core ARM MMU/page-table construction code: memory-type policy table, cache-policy boot params, fixmap setup, lowmem/kernel/device mappings, and final `paging_init()` sequence. Important symbols/config: globals `top_pmd`, `user_pmd_table`, `pgprot_user/kernel`, `mem_types[]`, `build_mem_type_table()`, the mapping constructors `create_mapping()`/`create_mapping_late()`/`iotable_init()`, early fixmap machinery, `adjust_lowmem_bounds()`, `devicemaps_init()`, and the final `paging_init()`/`early_mm_init()` entry points. Integration/risk/study notes: this is the center of subset A; it synthesizes CPU/cache policy, page-table format, static IO maps, kernel/lowmem layout, and later helpers like `set_ptes()`, so the most important study path is `build_mem_type_table()` plus the mapping pipeline from `prepare_page_table()` through `map_lowmem()`, `map_kernel()`, and `devicemaps_init()`.
