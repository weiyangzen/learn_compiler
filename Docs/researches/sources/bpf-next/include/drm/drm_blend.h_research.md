# Research: sources/bpf-next/include/drm/drm_blend.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_blend.h`
- Purpose: defines common plane blending/rotation/zpos/color property helpers.
- Important symbols: blend-mode constants (`DRM_MODE_BLEND_PREMULTI`, `COVERAGE`, `PIXEL_NONE`), `DRM_BLEND_ALPHA_OPAQUE`, rotation helper `drm_rotation_90_or_270()`, property creation helpers for alpha/rotation/zpos/blend mode/background color, and `drm_atomic_normalize_zpos()`.
- Dependencies: `linux/list.h`, `linux/ctype.h`, `drm_mode.h`, and forward-declared atomic/KMS objects.
- Integration role: lets drivers expose consistent standard plane properties to userspace while reusing DRM core validation/normalization behavior, especially for z-position ordering.
- Risks: supported rotation masks and zpos ranges are driver-defined; exposing incorrect limits produces user-visible ABI problems. `drm_atomic_normalize_zpos()` implies that per-plane zpos values may need canonicalization before hardware programming.
- Study notes: this header is mostly property plumbing. The inline rotation check is a small but common utility for layout calculations and stride handling.
