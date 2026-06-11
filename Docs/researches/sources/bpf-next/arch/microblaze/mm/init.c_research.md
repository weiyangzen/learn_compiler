# Research: sources/bpf-next/arch/microblaze/mm/init.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/mm/init.c`
Implements early memory/MMU initialization: global memory bounds, zone limits, `paging_init()`, `setup_memory()`, `mem_init()`, `page_is_ram()`, command-line `mem=` limiting, `mmu_init_hw()`, and `mmu_init()`.

Important symbols/config include exported `memory_start`, `memory_size`, `min_low_pfn`, `max_low_pfn`, `CONFIG_HIGHMEM`, `CONFIG_LOWMEM_SIZE`, `CONFIG_KERNEL_START`, and the `protection_map[]` used by `DECLARE_VM_GET_PAGE_PROT`. Integration role is boot-time memory discovery, reservation, RAM mapping via `mapin_ram()`, and MMU hardware setup including the MicroBlaze ZPR register. Risks: direct mutation of `memblock.memory.regions[0]`, hard assumptions about a single memory region, and architecture-specific protection-map encodings.
