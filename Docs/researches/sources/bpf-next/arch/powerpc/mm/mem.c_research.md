# Research: sources/bpf-next/arch/powerpc/mm/mem.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/mem.c`
- Purpose: generic memory-management glue for hotplug linear mappings, zone sizing, paging init, late MM preinit, `/proc/iomem` RAM resources, `devmem`, and execmem layout.
- Important symbols/config: `arch_add_memory()`, `arch_remove_memory()`, `arch_zone_limits_init()`, `paging_init()`, `arch_mm_preinit()`, `free_initmem()`, `devmem_is_allowed()`, `execmem_arch_setup()`.
- Dependencies/integration: coordinates with memblock, hotplug `create_section_mapping()/remove_section_mapping()` hooks, KASAN late init, SWIOTLB, CMA reservations, ftrace, and vmalloc/module regions.
- Risks: linear mapping hotplug is serialized by `linear_mapping_mutex`; partial failures must unwind both direct-map and `__add_pages()` state. Execmem ranges are architecture-specific and branch-distance-sensitive.
- Study notes: this is the post-bootstrap integration layer where arch-specific MM capabilities are exposed to generic Linux MM.
