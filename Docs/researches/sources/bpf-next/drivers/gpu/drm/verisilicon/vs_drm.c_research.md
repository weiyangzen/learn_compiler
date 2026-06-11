# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_drm.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_drm.c`
- Purpose: DRM device glue for the Verisilicon driver, wiring GEM DMA dumb buffers, mode config, KMS object creation, vblank, poll, registration, and shutdown.
- Important symbols: `vs_gem_dumb_create()` enforces 128-byte pitch alignment; `vs_drm_driver`; `vs_mode_config_init()`; `vs_drm_initialize()/finalize()/shutdown_handler()/handle_irq()`.
- Dependencies/integration: allocates `struct vs_drm_dev`, initializes one `vs_crtc` and one `vs_bridge` per hardware display, sets up DRM fbdev DMA helpers through driver macros, and dispatches VSYNC bits to `drm_crtc_handle_vblank()`.
- Risks/study notes: output slots are filled only when `vs_bridge_init()` succeeds; skipped outputs are tolerated. Driver max framebuffer size is fixed at 8192x8192 regardless of identity.
