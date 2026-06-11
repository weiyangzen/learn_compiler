# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_fbdev.h

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_fbdev.h`
Header for fbdev emulation hooks. It conditionally exports `omap_fbdev_driver_fbdev_probe()` and `omap_fbdev_setup()` behind `CONFIG_DRM_FBDEV_EMULATION`, and defines `OMAP_FBDEV_DRIVER_OPS` for embedding into the DRM driver struct. Integration role is compile-time wiring between core driver registration and optional fbdev support. Study note: the macro-based pattern keeps the main driver source free of many `#ifdef`s.
