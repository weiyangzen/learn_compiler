# Research: sources/bpf-next/arch/x86/mm/init_32.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/init_32.c`
- Purpose: 32-bit x86 MM early init and page-table construction for lowmem/highmem kernels; handles direct mapping setup, fixmap/pkmap page-table population, highmem sizing, low/high PFN discovery, and final text/rodata protection.
- Important symbols/config: `one_md_table_init()`, `one_page_table_init()`, `page_table_range_init()`, `kernel_physical_mapping_init()` (two-pass mapping to obey Intel TLB guidance), `sync_initial_page_table()`, `native_pagetable_init()`, `parse_highmem()`, `find_low_pfn_range()`, `mark_rodata_ro()`, `mark_nxdata_nx()`. Behavior changes heavily under `CONFIG_X86_PAE` and `CONFIG_HIGHMEM`.
- Dependencies/integration/risks/study notes: depends on low-page allocators from `mm_internal.h`, global boot tables like `swapper_pg_dir`, and x86 CPA/set_memory APIs. Risk areas are subtle PAE vs folded-level handling, kmap/fixmap nonlinear PTE relocation, and highmem boot-arg trimming. Study the mapping two-pass, then the highmem sizing path, then the late RO/NX hardening path.
