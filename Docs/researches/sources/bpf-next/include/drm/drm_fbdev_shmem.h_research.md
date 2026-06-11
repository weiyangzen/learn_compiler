# Research: sources/bpf-next/include/drm/drm_fbdev_shmem.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_fbdev_shmem.h`
Same pattern as the DMA variant, but for SHMEM-backed fbdev emulation via `drm_fbdev_shmem_driver_fbdev_probe()` and `DRM_FBDEV_SHMEM_DRIVER_OPS`. It slots into `drm_driver.fbdev_probe`. Study point: these wrapper headers exist to keep driver tables declarative and config-safe.
