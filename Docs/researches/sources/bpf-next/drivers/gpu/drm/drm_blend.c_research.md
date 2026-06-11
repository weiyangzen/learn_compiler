# Research: sources/bpf-next/drivers/gpu/drm/drm_blend.c

Source group: `group-001626-c2b56f86c436`
Grouped report: `Docs/researches/groups/group-001626-c2b56f86c436_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_blend.c`
- Purpose: DRM core support for standard plane blending/composition properties and z-position normalization.
- Important symbols: property creators `drm_plane_create_alpha_property`, `drm_plane_create_rotation_property`, `drm_plane_create_zpos_property`, `drm_plane_create_zpos_immutable_property`, `drm_plane_create_blend_mode_property`, `drm_crtc_attach_background_color_property`; helpers `drm_rotation_simplify()` and `drm_atomic_normalize_zpos()`.
- Configuration model: documents canonical plane composition properties (`SRC_*`, `CRTC_*`, `FB_ID`, `CRTC_ID`) and optional extensions for alpha, rotation/reflection, zpos, pixel blend mode, scaling filter, and CRTC background color. Defaults are written into live plane/CRTC state when properties are created.
- Z-order handling: `drm_atomic_normalize_zpos()` marks CRTCs whose plane zpos changed or plane mask changed, gathers all plane states for the CRTC, sorts by requested `zpos` then plane ID, and assigns dense `normalized_zpos` values starting at 0.
- Dependencies/integration: depends on DRM property creation/attachment APIs, atomic state iteration/macros, and is consumed by atomic-check paths that call `drm_atomic_normalize_zpos()` before plane validation/commit.
- Risks/study notes: supported rotation must include exactly one rotation bit in the default and must be a subset of the advertised mask; blend-mode helper requires `PREMULTI` support because legacy userspace assumes that default; normalization allocates an array sized to `num_total_plane`, so callers must tolerate allocation failure during atomic check. This file defines policy and metadata; actual hardware enforcement happens in driver atomic checks/updates.
