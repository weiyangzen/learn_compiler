# Research: sources/bpf-next/include/drm/drm_rect.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_rect.h`
Purpose: rectangle math utilities used heavily in KMS clipping/scaling. Important symbols: `drm_rect`, init/format macros, inline helpers for init/translate/resize/downscale/width/height/visibility/equality/fixed-point conversion/overlap, and prototypes for intersect, scaled clipping, scaling-factor calculation, debug printing, and rotation. Dependencies: only basic kernel types. Integration role: shared geometry primitives for plane checks and damage/scaling helpers; risks are 16.16 fixed-point confusion and the explicit layout dependency with `struct drm_mode_rect`. Study notes: `drm_plane_state_src()`/`dest()` in `drm_plane.h` build directly on this type.
