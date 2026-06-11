# Research: sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_plane.h

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_plane.h`
- Purpose: external interface for i9xx primary-plane helpers.
- Important symbols: `i965_plane_max_stride()`, `vlv_plane_min_alignment()`, `i9xx_check_plane_surface()`, `i965_plane_surf_offset()`, `intel_primary_plane_create()`, `i9xx_get_initial_plane_config()`, `i9xx_fixup_initial_plane_config()`.
- Dependencies: forward declarations for plane/crtc/framebuffer/display types; `#ifdef I915` stubs.
- Integration role: exposes the parts of `i9xx_plane.c` reused by other display code while hiding the internal register programming helpers.
- Risks: the fallback stub for `i965_plane_max_stride()` uses a different parameter type name (`u32 pixel_format`) than the real declaration; harmless as a separate build path but worth noticing.
- Study notes: there is also a visible typo in `vlv_plane_min_alignment()`’s header declaration parameter name (`colot_plane`), which does not affect ABI but is a maintenance smell.
