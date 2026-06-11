# Research: sources/bpf-next/drivers/gpu/drm/tegra/gem.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/gem.c`
- Purpose: core Tegra GEM/BO implementation, covering allocation, IOMMU mapping, DMA-BUF import/export, host1x pin/unpin/mmap operations, mmap fault handling, and dumb-buffer support.
- Important symbols: `tegra_bo_create*()`, `tegra_bo_iommu_map()/unmap()`, `tegra_bo_pin()/unpin()`, `__tegra_gem_mmap()`, PRIME ops (`tegra_gem_prime_*`), `tegra_bo_free_object()`.
- Dependencies/integration: spans DRM GEM, host1x BO API, DMA API, IOMMU API, DRM MM allocator, SG tables, and DMA-BUF. Display and engines consume `host1x_bo`/GEM objects through this layer.
- Risks/study notes: lifetime and mapping mode split is central: DMA API path uses contiguous `dma_alloc_wc()`, IOMMU path uses page arrays + SG + internally managed IOVA. Imported dma-bufs under IOMMU are attached/map-attached on import, then also attach/map on per-device pin for non-DRM devices; study call chains carefully to avoid mixing the two mapping models.
- Study focus: error unwinds are dense; imported-buffer cleanup in `tegra_bo_import()`/`tegra_bo_free_object()` and page-backed mmap behavior (`VM_MIXEDMAP` vs `dma_mmap_wc`) are the high-value paths.
