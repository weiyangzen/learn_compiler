# Research: sources/bpf-next/drivers/gpu/drm/drm_plane_helper.c

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_plane_helper.c`
- Purpose: helper layer for non-atomic primary plane support built on top of older CRTC configuration hooks.
- Important symbols: `drm_plane_helper_check_update()` wraps atomic plane-state validation logic for legacy callers; `drm_plane_helper_update_primary()` translates a primary-plane update into a `set_config()` call on the CRTC; `drm_plane_helper_disable_primary()` rejects disabling; `drm_plane_helper_destroy()` provides a default free path.
- Dependencies/configuration: depends on atomic helper validation despite serving non-atomic drivers, CRTC connector enumeration under `connection_mutex`, and legacy `set_config` CRTC hooks.
- Integration role: transitional glue for older drivers that model the primary plane implicitly through CRTC state instead of true standalone plane handling.
- Risks: explicitly not suitable for atomic drivers; connector discovery assumes `connection_mutex` is already held; inability to disable primary plane is a legacy limitation surfaced as `-EINVAL`.
- Study notes: visible-region clipping/scaling validation is delegated to atomic helpers even in legacy mode, which makes this a compatibility shim rather than separate policy logic.
