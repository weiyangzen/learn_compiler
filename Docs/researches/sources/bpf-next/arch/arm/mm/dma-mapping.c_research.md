# Research: sources/bpf-next/arch/arm/mm/dma-mapping.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/dma-mapping.c`
Purpose: full ARM DMA allocation, remapping, cache-maintenance, CMA, atomic pool, and optional IOMMU-backed DMA implementation. Important symbols/config: allocator framework (`arm_dma_allocator`, `__dma_alloc`, `__arm_dma_free`), zero/flush path `__dma_clear_buffer()`, atomic coherent pool init, CMA remap helpers, `arch_sync_dma_for_device/cpu()`, and a large `CONFIG_ARM_DMA_USE_IOMMU` block with IOVA bitmap management, page-array allocations, `iommu_ops`, and exported attach/detach/mapping helpers. Integration/risk/study notes: this is a core arch DMA subsystem entry point consumed by generic DMA API; high-risk areas are ownership/caching transitions, highmem handling in `dma_cache_maint_page()`, the side list `arm_dma_bufs` used to match frees, and the IOMMU bitmap/mapping lifecycle where leaks or mis-sized unmaps can corrupt device-visible address space.
