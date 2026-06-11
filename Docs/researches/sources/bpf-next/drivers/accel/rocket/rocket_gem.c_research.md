# Research: sources/bpf-next/drivers/accel/rocket/rocket_gem.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_gem.c`
- Purpose: Rocket GEM/shmem buffer management plus BO creation/prep/fini ioctls.
- Important symbols/configuration: custom GEM free path `rocket_gem_bo_free()`, `rocket_gem_create_object()`, IOMMU mapping via `drm_mm` + `iommu_map_sgtable()`, and CPU/device sync ioctls `rocket_ioctl_prep_bo()` / `rocket_ioctl_fini_bo()`.
- Dependencies: DRM shmem helpers, per-file IOMMU domain from `rocket_drv.c`, DMA sync APIs, and reservation objects for prep waits.
- Integration role: allocates shared-memory GEM BOs, assigns them device IOVA space within the file’s domain, and exposes mmap offset + DMA address to userspace.
- Risks: `drm_mm_insert_node_generic()` return is overwritten by `iommu_map_sgtable()` without an early check; if insertion failed, later cleanup may act on an uninitialized node. Free path assumes `bo->domain` and `bo->mm` were fully initialized.
