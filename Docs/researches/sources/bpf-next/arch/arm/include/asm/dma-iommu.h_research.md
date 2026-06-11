# Research: sources/bpf-next/arch/arm/include/asm/dma-iommu.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/dma-iommu.h`
Purpose: ARM DMA-IOMMU mapping API and data structure. `struct dma_iommu_mapping` holds domain, bitmap allocator state, base, lock, and refcount; public APIs create/release mappings and attach/detach devices. Depends on IOMMU, scatterlist, Kref, and MM types; this is the arch layer that ties ARM DMA APIs to IOMMU-backed address spaces. Risks/study: allocation state is bitmap-based and likely shared across devices, so lifetime/refcount correctness is critical though implementations are not shown here.
