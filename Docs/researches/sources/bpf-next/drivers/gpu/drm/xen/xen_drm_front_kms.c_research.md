# Research: sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_kms.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_kms.c`
- Purpose: DRM/KMS glue for the Xen frontend: framebuffer attach/detach, simple display pipe callbacks, page-flip completion, mode config, and pipeline initialization.
- Important symbols: `fb_create()` attaches backend framebuffer metadata after creating a GEM FB; `display_enable()/display_disable()` send backend set-config requests; `display_update()` caches pending vblank events and optionally sends page-flip RPCs; `xen_drm_front_kms_on_frame_done()` releases pending events from interrupt context.
- Dependencies: DRM atomic/simple-pipe/framebuffer helpers, frontend connector/core APIs.
- Integration role: presents Xen virtual outputs as DRM simple display pipes and maps backend frame-done events to DRM vblank events.
- Risks: timeout fallback via `pflip_to_worker` will release pending events even if backend frame completion is lost, preventing userspace hangs but hiding backend failure; `fb_cookie` parameter in `xen_drm_front_kms_on_frame_done()` is unused here; vblank is emulated by driver logic rather than true hardware timing.
- Study notes: `display_check()` forces `crtc_state->no_vblank = false` specifically to stop generic helpers from faking vblank events.
