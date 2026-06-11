# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_gem.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_gem.c`
- Purpose: GEM/BO implementation for shared BOs, device heap BOs, device-local BO views, imported dma-bufs, user-buffer dma-bufs, mmap/HMM tracking, cache sync, and BO usage accounting.
- Key symbols/config: heap alloc/free (`amdxdna_gem_heap_alloc/free`), `amdxdna_gem_vmap()`, UVA/device-address helpers, HMM notifier path, GEM object funcs for shmem vs dev BOs, BO creation ioctls, pin/unpin, and `amdxdna_drm_sync_bo_ioctl()`.
- Dependencies/integration: tightly coupled to runtime PM, IOMMU/SVA mode (`amdxdna_iommu_*`, `amdxdna_pasid_on()`), hwctx HMM invalidation callback, and imported user-buffer support from `amdxdna_ubuf.c`.
- Risks/study notes: BO type checks in some paths are subtle (`AMDXDNA_BO_DEV` piggybacks heap object mapping); HMM invalidation flips shared flags under `notifier_lock` and queues unregister work, so races around `uva` caching and imported mappings deserve scrutiny; explicit cache flush ioctl exists because device is non-coherent.
