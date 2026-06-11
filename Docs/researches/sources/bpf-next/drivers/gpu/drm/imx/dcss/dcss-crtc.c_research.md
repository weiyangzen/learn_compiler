# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-crtc.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-crtc.c`
- Purpose: DRM CRTC implementation for DCSS, including vblank enable/disable, atomic flush/enable/disable, and vblank IRQ handling.
- Important symbols: `dcss_enable_vblank()`, `dcss_disable_vblank()`, `dcss_crtc_atomic_*()`, `dcss_crtc_irq_handler()`, `dcss_crtc_init()`.
- Dependencies: DRM atomic/vblank helpers, platform IRQ, PM runtime, DTG/CTXLD/SS helpers from the DCSS core.
- Integration role: drives runtime PM and DTG/SS sequencing for scanout, and ties vblank delivery to DTG status.
- Risks: disable flow waits up to 100 ms for `disable_completion`; CTXLD kick IRQ remains enabled across some states for suspend correctness; one primary plane only is initialized here.
- Study notes: vblank is only handled if CTXLD is flushed, coupling event delivery to context-loader progress.
