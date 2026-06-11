# Research: sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_plane.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_plane.c`
- Purpose: primary-plane implementation for tilcdc.
- Important symbols/config: `tilcdc_plane_atomic_check()` enforces full-screen, origin-zero, exact-pitch scanout and flags `crtc_state->mode_changed` on pixel-format changes; `tilcdc_plane_atomic_update()` delegates fb flips to `tilcdc_crtc_update_fb()`.
- Dependencies/integration: tightly coupled to the single tilcdc CRTC and its full-frame scanout model; plane formats come from `priv->pixelformats`.
- Risks/study notes: there is no overlay/scaling/cropping model here; pixel format changes require modeset because hardware mode programming depends on framebuffer format.
