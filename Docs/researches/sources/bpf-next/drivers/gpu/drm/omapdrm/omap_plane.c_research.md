# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_plane.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_plane.c`
- Purpose: OMAP DRM plane implementation with atomic checking, framebuffer pin/unpin, overlay assignment, and DISPC programming.
- Important symbols: `struct omap_plane_state` extends `drm_plane_state` with `overlay` and optional `r_overlay`; `struct omap_plane`; helper callbacks `prepare_fb/cleanup_fb/atomic_check/atomic_update/atomic_disable`; `omap_plane_init()`.
- Dependencies: DRM atomic helpers, GEM plane helper, framebuffer helpers (`omap_framebuffer_*`), DISPC overlay APIs, global overlay state, CRTC helpers, fourcc/format metadata.
- Integration role: validates per-plane visibility/scaling/rotation/zpos, chooses one or two hardware overlays, then programs them during commit with scanout addresses prepared by framebuffer code.
- Risks: dual-overlay split rules for oversized widths are delicate, especially odd-width YUV handling; atomic update disables both overlays if right-overlay setup fails after left overlay succeeded; some validation comments admit real scaling limits are deferred to later DISPC commit checks.
- Study notes: read `omap_plane_atomic_check()` first; it captures the driver’s policy for overlay scarcity, scaling caps, supported formats, and when reassignment occurs.
