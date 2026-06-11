# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_drv.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_drv.c`
Purpose: top-level Meson DRM master driver that allocates the DRM device, initializes VPU/VENC/VPP/VIU state, binds optional components, creates encoders/planes/CRTC, and registers the KMS device. Important symbols: `meson_drv_bind_master()`, `meson_irq()`, `meson_vpu_init()`, mode-config setup, component-master probe/remove, and SoC-specific limit table `meson_drm_soc_attrs`. Dependencies: DRM GEM DMA/fbdev helpers, component framework, Meson canvas, OF graph, aperture removal, and submodules like encoder/plane/crtc/overlay/AFBCD code. Integration role: central orchestrator for the Meson display stack; it owns the shared `struct meson_drm` and optional component binding to external HDMI blocks. Risks/study notes: there are many unwind paths and partial-bind cases; if endpoints exist but no component matches, it falls back to binding without components; power-management resume reinitializes hardware blocks before helper resume, so state restoration depends on those lower-level init routines.
