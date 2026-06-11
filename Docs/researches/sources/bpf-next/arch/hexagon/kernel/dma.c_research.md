# Research: sources/bpf-next/arch/hexagon/kernel/dma.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/dma.c`
Purpose: DMA cache maintenance and coherent-pool init. Key items: `arch_sync_dma_for_device()` maps a physical address to virtual and cleans/invalidates/flushed dcache by direction; `hexagon_dma_init()` initializes the global coherent pool at `PFN_PHYS(max_low_pfn)`. Dependencies/integration: relies on cache routines from `mm/cache.c`, `phys_to_virt`, and `hexagon_coherent_pool_size` from MM init. Risks/study: assumes coherent pool space was carved out earlier by backing off `max_low_pfn`.
