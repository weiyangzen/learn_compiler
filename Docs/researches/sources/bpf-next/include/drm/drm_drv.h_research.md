# Research: sources/bpf-next/include/drm/drm_drv.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_drv.h`
Defines `enum drm_driver_feature` and the driver vtable `drm_driver`, plus device allocation/registration helpers and feature-query helpers. Important hooks cover file open/close, old load/unload paths, debugfs init, GEM object creation/import, dumb buffer creation/mapping, fbdev probe, and fdinfo reporting. It depends on `drm_device.h`, kernel file ops/IRQ types, and render/accel feature policy. Risks are mostly architectural: many callbacks are deprecated legacy surfaces, while helpers like `drm_drv_uses_atomic_modeset()` reveal that internal atomic usage and public `DRIVER_ATOMIC` exposure are intentionally अलग concepts.
