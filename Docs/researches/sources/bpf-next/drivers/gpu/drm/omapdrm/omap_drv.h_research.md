# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_drv.h

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_drv.h`
Primary private header for OMAP DRM. It defines logging macros, `omap_drm_pipeline`, `omap_global_state`, and `omap_drm_private`, aggregating shared subsystem state such as pipes, planes, overlays, workqueue, object list, IRQ wait state, bandwidth limit, and fbdev pointer. Depends on DSS, DRM atomic/GEM, and local component headers; integration role is the cross-module state container used by the driver core and helpers. Study note: this struct is the best quick reference for what the driver owns globally.
