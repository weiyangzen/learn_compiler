# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_fb.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_fb.c`
Framebuffer implementation for OMAP DRM, including supported format whitelist, GEM-backed framebuffer creation, pin/unpin for scanout, dirty->manual flush, and scanout address calculation for linear and tiled/rotated buffers. Important pieces are `omap_framebuffer_update_scanout()`, `drm_rotation_to_tiler()`, `omap_framebuffer_pin()/unpin()`, and format validation in `omap_framebuffer_init()`. Depends on DRM framebuffer helpers, OMAP GEM tiler helpers, and overlay info types; integration role is the translation layer from DRM framebuffer/plane state into hardware scanout parameters. Risks: tiled rotation semantics are easy to get wrong, dual-overlay split handling is format-sensitive, and there is a likely debugfs print bug using `fb->offsets[n]` instead of `[i]`.
