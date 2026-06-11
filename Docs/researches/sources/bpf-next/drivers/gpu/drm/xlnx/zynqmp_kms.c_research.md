# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_kms.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_kms.c`
- Purpose: DRM/KMS implementation for the memory/DMA mode of ZynqMP DPSUB: planes, CRTC, encoder/bridge hookup, dumb buffer constraints, framebuffer pitch alignment, vblank handling, and DRM device registration.
- Important symbols: plane helpers call into `zynqmp_disp_layer_*`; graphics layer is primary and video layer overlay; CRTC enable programs pixel clock and enables the display block; `zynqmp_dpsub_drm_handle_vblank()` forwards DP vblank IRQs into DRM; `zynqmp_dpsub_dumb_create()` and `zynqmp_dpsub_fb_create()` enforce DMA alignment.
- Dependencies: DRM atomic/helpers/fbdev DMA/GEM DMA/bridge connector APIs, clocks/runtime PM, and the display/DP/subsystem APIs.
- Integration role: exposes the DPSUB as a standard DRM device when running from memory-backed layers rather than purely live bridge input.
- Risks: plane update always re-enables the layer after DMA update; CRTC disable manually disables the primary plane path if present; DRM cleanup relies on drmm-managed lifetime plus explicit unplug/shutdown/encoder cleanup; pitch alignment is silently adjusted in framebuffer creation.
- Study notes: the KMS path is skipped entirely in live-input-only mode. `drm_client_setup_with_fourcc(drm, DRM_FORMAT_RGB888)` seeds fbdev emulation.
