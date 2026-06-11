# Research: sources/bpf-next/drivers/gpu/drm/drm_gem_dma_helper.c

Source group: `group-001632-d67772fb1a82`
Grouped report: `Docs/researches/groups/group-001632-d67772fb1a82_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_gem_dma_helper.c`
- Purpose: GEM backend for DMA-contiguous or IOMMU-contiguous buffers, including allocation, mmap, PRIME import, sg-table export, and dumb-buffer creation.
- Important symbols/configuration: internal allocator `__drm_gem_dma_create()`, public `drm_gem_dma_create()`, `drm_gem_dma_free()`, dumb-buffer helpers, `drm_gem_dma_get_sg_table()`, PRIME import helpers, `drm_gem_dma_vmap()`, and `drm_gem_dma_mmap()`. Default object funcs are bundled in `drm_gem_dma_default_funcs`.
- Dependencies: DMA API (`dma_alloc_wc`, `dma_alloc_noncoherent`, `dma_mmap_wc`, `dma_get_sgtable`), GEM core object init/mmap-offset helpers, PRIME/dma-buf import/export, and DRM dumb-buffer helpers.
- Integration role: intended for drivers whose hardware wants a contiguous DMA view. It supplies ready-made `drm_gem_object_funcs` behavior and PRIME import policies, including a variant that guarantees a kernel virtual mapping.
- Risks: imported buffers must be effectively contiguous (`drm_prime_get_contiguous_size()` check); otherwise import fails. mmap behavior differs for noncoherent mappings, and freeing must match the original allocation path exactly. `drm_gem_dma_mmap()` depends on prior generic GEM mmap setup and manually drops the VMA-held ref on failure.
- Study notes: “contiguous” here means contiguous for the device’s DMA address space, not necessarily physical contiguity when an IOMMU is involved. Private objects skip shmem backing and default to write-combine behavior for dma-buf mappings.
