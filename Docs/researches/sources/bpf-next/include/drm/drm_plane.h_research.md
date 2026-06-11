# Research: sources/bpf-next/include/drm/drm_plane.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_plane.h`
Purpose: core KMS plane API and state model. Important symbols: `drm_plane_state` with geometry, blending, color, fence, damage-clip, and commit fields; `drm_plane_funcs`; `enum drm_plane_type`; `drm_plane`; allocation helpers (`drm_universal_plane_init`, `drmm_universal_plane_alloc`, `drm_universal_plane_alloc`); iterators and property helpers. Dependencies: mode objects, color management, rectangles, modeset locks, atomic state, debug/panic plumbing. Integration role: central contract for plane registration, atomic duplication/destruction, property handling, and format/modifier exposure; risks are state lifetime bugs, legacy-vs-atomic field misuse (`plane->fb/crtc` vs `state->fb/crtc`), and failure to honor property/format invariants. Study notes: focus on `drm_plane_state` comments and the mandatory atomic hooks.
