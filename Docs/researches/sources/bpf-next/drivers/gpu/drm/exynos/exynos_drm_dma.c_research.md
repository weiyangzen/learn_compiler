# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_dma.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_dma.c`
- Central DMA/IOMMU registration helper for Exynos DRM subdrivers: establishes shared DMA mapping state in `struct exynos_drm_private`, attaches/detaches component devices, and tears mappings down at driver shutdown.
- Important configuration branches are `CONFIG_EXYNOS_IOMMU`, `CONFIG_ARM_DMA_USE_IOMMU`, and `CONFIG_IOMMU_DMA`; `priv->dma_dev` becomes the canonical DMA device, while `priv->mapping` stores either an ARM DMA-IOMMU mapping or an IOMMU domain.
- Risks/study notes: behavior collapses to no-op stubs when configs are absent; attach requires identical DMA ops between master and subdevice; `exynos_drm_cleanup_dma()` always calls `arm_iommu_release_mapping()` behind the `CONFIG_EXYNOS_IOMMU` guard, so read it together with the compile-time stubs.
