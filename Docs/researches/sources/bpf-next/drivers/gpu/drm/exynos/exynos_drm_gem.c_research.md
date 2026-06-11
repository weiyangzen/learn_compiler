# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_gem.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_gem.c`
- Exynos GEM memory manager: allocates DMA-backed GEM buffers with Exynos cache/contiguity flags, exposes create/map/get IOCTLs, supports dumb buffers, implements mmap behavior, and provides PRIME import/export helpers.
- Key symbols are `struct exynos_drm_gem`, `exynos_drm_gem_create()`, `exynos_drm_alloc_buf()`, `exynos_drm_gem_dumb_create()`, `exynos_drm_gem_mmap()`, and PRIME hooks like `exynos_drm_gem_prime_import_sg_table()`; behavior depends on `is_drm_iommu_supported()` and DMA attributes such as `DMA_ATTR_FORCE_CONTIGUOUS` and `DMA_ATTR_WRITE_COMBINE`.
- Risks/study notes: noncontiguous requests are silently downgraded when no IOMMU exists; PRIME SG import accepts only DMA-contiguous mappings and sets contig/noncontig flags heuristically; pair with framebuffer and IPP code to see how `dma_addr`, `cookie`, and `kvaddr` are consumed.
