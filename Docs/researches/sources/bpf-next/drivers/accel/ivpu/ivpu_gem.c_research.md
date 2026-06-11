# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_gem.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_gem.c`
- Purpose: DRM GEM-shmem BO implementation for the NPU, including VPU address allocation, MMU binding, import/export restrictions, BO ioctls, and debug listing.
- Important symbols: `struct drm_gem_object_funcs ivpu_gem_funcs`, `ivpu_bo_bind()`, `ivpu_bo_alloc_vpu_addr()`, `ivpu_bo_unbind_all_bos_from_context()`, `ivpu_gem_prime_import()`, `ivpu_bo_create*_...`, `ivpu_bo_wait_ioctl()`, `ivpu_bo_list()`.
- Dependencies/integration: bridges DRM shmem/imported dma-bufs with ivpu MMU contexts/ranges and driver BO tracking list.
- Risks/study notes: BOs are mapped into both IOMMU and device MMU; lifetime and locking use `dma_resv`, xarray/MMU bookkeeping, and global BO list traversal. `prime_handle_to_fd` re-export is blocked in `ivpu_drv.c`, complementing import behavior here.
