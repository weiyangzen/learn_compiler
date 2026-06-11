# Research: sources/bpf-next/include/drm/drm_fbdev_ttm.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_fbdev_ttm.h`
Analogous fbdev-emulation wrapper for TTM-backed drivers, exposing `drm_fbdev_ttm_driver_fbdev_probe()` and `DRM_FBDEV_TTM_DRIVER_OPS`. It depends only on fb helper types and `CONFIG_DRM_FBDEV_EMULATION`. Integration role is again driver-table composition rather than new state.
