# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_universal_plane.h

Source group: `group-001670-2bac7a729310`
Grouped report: `Docs/researches/groups/group-001670-2bac7a729310_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_universal_plane.h`

Purpose: public interface for the SKL/ICL universal plane implementation.

Important symbols/configuration:
- Creation and boot-state helpers: `skl_universal_plane_create()`, `skl_get_initial_plane_config()`, `skl_fixup_initial_plane_config()`.
- Reusable helpers exported to other display code: `skl_format_to_fourcc()`, `skl_calc_main_surface_offset()`, `icl_link_nv12_planes()`, `icl_is_nv12_y_plane()`, `icl_hdr_plane_mask()`, `icl_is_hdr_plane()`, `skl_plane_aux_dist()`.

Dependencies:
- Forward declarations for `intel_display`, `intel_crtc`, `intel_plane_state`, `skl_ddb_entry`, `skl_wm_level`, `pipe`, and `plane_id`.

Integration role:
- Allows other display components to create planes, inspect inherited hardware state, link split NV12 planes, and reuse surface/AUX helpers without pulling in the large `.c` implementation.

Risks:
- Small header, but exported helpers expose generation-specific semantics; callers must already understand the HDR/NV12 plane split model.

Study notes:
- Use this as the map of cross-file entry points from `skl_universal_plane.c`.
