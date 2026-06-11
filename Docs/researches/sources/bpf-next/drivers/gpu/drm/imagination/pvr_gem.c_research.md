# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_gem.c

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_gem.c`
- Purpose: PowerVR GEM/shmem implementation: object creation, export/mmap policy, CPU mapping with cache sync, zeroing, handle conversion, and DMA-address lookup.
- Important symbols/configuration: `pvr_gem_object_flags_validate()`, `pvr_gem_object_create()`, `pvr_gem_object_vmap()/vunmap()`, `pvr_gem_get_dma_addr()`, `PVR_BO_CPU_CACHED` handling, and the custom `drm_gem_object_funcs`.
- Dependencies: built on DRM shmem GEM helpers, DMA-buf export, reservation locks, sg_table syncing, and device DMA coherency attributes.
- Integration role: this is the memory substrate used by FW objects, free lists, HWRT structures, and likely user BOs. Firmware code relies heavily on its zeroed allocation and cache-coherent vmap/vunmap behavior.
- Risks: object zeroing happens immediately after creation and before most higher-level setup; `pvr_gem_get_dma_addr()` assumes `sgt` exists; CPU cache sync correctness depends on `PVR_BO_CPU_CACHED` and SG mapping state.
- Study notes: the driver’s security/ownership rules show up here: FW-protected BOs cannot be exported or userspace-mapped, and invalid flag combinations are rejected centrally.
