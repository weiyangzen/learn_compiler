# Research: sources/bpf-next/arch/hexagon/mm/init.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/mm/init.c`
Purpose: architecture memory initialization and protection-map setup. Key items: tracks `bootmem_lastpg`, `__phys_offset`, `max_kernel_seg`, `_dflt_cache_att`, `kmap_generation`; `setup_arch_memory()` sizes RAM from `mem=` or defaults, adds/reserves memblock regions, carves uncached DMA reserve, patches `swapper_pg_dir` entries beyond real memory, and calls `paging_init()`; `protection_map[]` maps `VM_*` flags to PTE bits. Dependencies/integration: central to boot/MM bring-up and DMA pool placement. Risks/study: many assumptions are fixed-width and first-gigabyte-specific; kernel/DMA mappings are rewritten in-place in the segment table.
