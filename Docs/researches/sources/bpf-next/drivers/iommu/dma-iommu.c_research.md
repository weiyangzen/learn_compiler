# Research: sources/bpf-next/drivers/iommu/dma-iommu.c

Source group: `group-002048-eb3061fdec5d`
Grouped report: `Docs/researches/groups/group-002048-eb3061fdec5d_research.md`

## `sources/bpf-next/drivers/iommu/dma-iommu.c`
- Purpose: generic DMA-API glue for IOMMU-backed devices, covering IOVA management, deferred flush queues, MSI remapping, SWIOTLB interaction, SG handling, and DMA allocation helpers.
- Important symbols/config: `struct iommu_dma_cookie`, `iommu_dma_msi_cookie`, flush-queue code (`queue_iova`, `fq_flush_iotlb`, `iommu_dma_init_fq()`), cookie lifecycle (`iommu_get_dma_cookie()`/`iommu_put_dma_cookie()`), domain setup (`iommu_dma_init_domain()`), map/unmap paths for linear and SG DMA, noncontiguous allocation helpers, and the explicit DMA-IOVA API (`dma_iova_try_alloc/link/sync/unlink/destroy`).
- Dependencies: IOMMU core, IOVA allocator, SWIOTLB, PCI P2PDMA, ACPI IORT / OF reserved-region helpers, memory-management helpers, MSI descriptors.
- Integration role: used by IOMMU drivers to back DMA domains and reserved-region handling; `arm-smmu.c` and `exynos-iommu.c` consume exported helpers from this file.
- Risks: the SG map path temporarily rewrites `scatterlist` offsets/lengths in-place; deferred flush mode can silently downgrade to strict DMA mode if queue setup fails; bounce-buffer handling for untrusted or unaligned devices adds several corner cases.
- Study notes: the core mental model is “IOVA allocation + iommu_map/unmap + optional queued free”; `iova_offset()`/`iova_align()` drive nearly every boundary calculation.
