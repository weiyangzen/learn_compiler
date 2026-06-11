# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_gem.c

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_gem.c`
- Implements Rockchip GEM memory management with two backends: IOMMU-backed page/SG mappings (`rockchip_gem_alloc_iommu()`) and direct DMA allocations (`rockchip_gem_alloc_dma()`), plus mmap, PRIME import/export, dumb buffers, and vmap/vunmap.
- Important symbols are `rockchip_gem_iommu_map/unmap`, `rockchip_gem_get_pages/put_pages`, `rockchip_gem_create_object`, `rockchip_gem_dumb_create`, `rockchip_gem_prime_get_sg_table`, and `rockchip_gem_prime_import_sg_table`; backend choice is driven by `drm->dev_private->domain`.
- Dependencies include DRM GEM/PRIME/DMA helpers, `drm_mm`, IOMMU, DMA-BUF, and the private MM lock from `rockchip_drm_private`. Risks/study notes: imported non-IOMMU buffers must map as one contiguous DMA range; `rockchip_drm_gem_object_mmap_iommu()` maps the whole page array regardless of `user_count`; `pages` presence is used as the backend discriminator during free/mmap.
