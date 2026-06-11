# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fbdev.h

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fbdev.h`
- Tiny config header that conditionally injects `.fbdev_probe` into `drm_driver` via `EXYNOS_DRM_FBDEV_DRIVER_OPS`.
- Main configuration switch is `CONFIG_DRM_FBDEV_EMULATION`; when disabled, the driver builds with `.fbdev_probe = NULL`.
- Study notes: the macro is consumed in `exynos_drm_drv.c`, so this header matters mostly for build-time composition, not runtime behavior.
