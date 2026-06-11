# Research: sources/bpf-next/drivers/gpu/drm/drm_rect.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_rect.c`
- Purpose: rectangle math helpers used across display plane/clipping/scaling/rotation code.
- Important symbols: intersection/clipping via `drm_rect_intersect()` and `drm_rect_clip_scaled()`; scale calculation via `drm_rect_calc_hscale()/vscale()` and internal `drm_calc_scale()` / `clip_scaled()`; transform/debug helpers `drm_rect_rotate()`, `drm_rect_rotate_inv()`, `drm_rect_debug_print()`.
- Dependencies/integration/risks: depends on `drm_rect`/mode rotation flags and DRM debug printing. Study the fixed-point scaling behavior: it rounds differently for upscaling vs downscaling to preserve pessimistic limits and avoid flipping scale direction during clipping. Risk is mostly boundary math, zero-width/height handling, and callers needing to understand that source and destination rectangles are mutated in place.
