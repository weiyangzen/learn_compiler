# Research: sources/bpf-next/include/linux/iommu-dma.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iommu-dma.h`
- Purpose: declarations for DMA-API implementations that route mappings through an IOMMU.
- Important symbols/config: `use_dma_iommu(dev)` keys off `dev->dma_iommu` under `CONFIG_IOMMU_DMA`; the rest are map/unmap/alloc/sync helpers for phys, SG, contiguous and noncontiguous buffers, mmap, sgtable export, and merge-boundary queries.
- Dependencies/integration/risks/study notes: integrates device DMA ops with IOMMU-backed address translation. This header exposes the surface area but not policy; callers must still match map/unmap and sync direction/attrs correctly. !`CONFIG_IOMMU_DMA` only stubs the boolean helper, not the function declarations.
