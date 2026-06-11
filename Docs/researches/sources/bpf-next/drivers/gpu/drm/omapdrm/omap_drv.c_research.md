# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_drv.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_drv.c`
Main OMAP DRM driver: atomic commit flow, global private-object state, pipeline discovery/connection, plane/encoder/connector/CRTC creation, ioctl table, DRM driver registration, fbdev setup, suspend/resume, and module init/exit. Key functions are `omap_atomic_commit_tail()`, `omap_atomic_check()` with custom zpos normalization, `omap_modeset_init()`, `omapdrm_init()/cleanup()`, and platform probe/remove/shutdown. It depends on nearly every local subsystem: DSS stack, planes/encoders/CRTCs, GEM, IRQ, fbdev, DMM, and DRM core helpers; integration role is the top-level KMS/GEM driver that assembles the hardware-specific pieces into a DRM device. Risks: pipeline/resource assumptions are strict, OMAP3 gets a special commit path, and failure cleanup spans many subsystems.
