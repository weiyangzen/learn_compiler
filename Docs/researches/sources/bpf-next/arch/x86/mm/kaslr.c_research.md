# Research: sources/bpf-next/arch/x86/mm/kaslr.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/kaslr.c`
- Purpose: x86_64 virtual-address randomization of major kernel memory regions: direct map, vmalloc, and vmemmap.
- Important symbols/config: `kaslr_regions[]` describes region order; `kernel_randomize_memory()` sizes each region in TB units, computes remaining entropy between `vaddr_start` and `CPU_ENTRY_AREA_BASE`, randomizes each base with PUD alignment, and updates `direct_map_physmem_end`. `init_trampoline_kaslr()` builds a low-memory trampoline mapping compatible with the randomized direct map.
- Dependencies/integration/risks/study notes: depends on global layout variables like `page_offset_base`, `vmalloc_base`, `vmemmap_base`, `max_pfn`, and paging-mode selection. Risk is tight coupling to layout constants and to `CONFIG_ZONE_DEVICE`, which can force the direct map to retain full physical reach and reduce entropy.
