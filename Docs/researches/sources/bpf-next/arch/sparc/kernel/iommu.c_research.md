# Research: sources/bpf-next/arch/sparc/kernel/iommu.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/iommu.c`
Purpose: generic sparc64 IOMMU DMA-mapping implementation for coherent and streaming mappings. Important symbols: `iommu_table_init()`, `dma_4u_alloc_coherent()`, `dma_4u_map_phys()`, `dma_4u_unmap_phys()`, `dma_4u_map_sg()`, `strbuf_flush()`, context allocation helpers, exported `dma_ops`. Dependencies: `iommu-common` allocator, IOPTE encoding macros, streaming-buffer hardware, platform `archdata.iommu`/`archdata.stc`, optional PCI quirk `ali_sound_dma_hack()`. Integration role: owns DVMA address allocation, IOMMU PTE programming, streaming-buffer synchronization, and scatterlist coalescing for sun4u/sun4v-style IOMMUs. Risks/study notes: context flush vs page flush behavior is hardware-dependent; dummy-page invalidation means stale mappings become harmless rather than absent; MMIO mappings via `DMA_ATTR_MMIO` are explicitly rejected in `map_phys()`.
