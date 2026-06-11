# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_plane_helper_test.c

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_plane_helper_test.c`
- Purpose: focused validation of `drm_atomic_helper_check_plane_state()` for clipping, rotation/reflection, positioning, scaling limits, and rounding behavior.
- Important symbols: fixed `crtc_state`, parameter struct `drm_check_plane_state_test`, `drm_plane_helper_init()`, `check_src_eq()`, `check_crtc_eq()`, and paired valid/invalid parameterized test sets.
- Dependencies: DRM atomic helper plane-state validation, rectangle helpers, framebuffer dimensions, and KUnit parameter infrastructure.
- Integration role: executable documentation for how source and destination rectangles are clipped and transformed into `plane_state->src` and `plane_state->dst`.
- Risks: harness uses synthetic `ZERO_SIZE_PTR` placeholders for plane/crtc links and a simple framebuffer, so only pure geometry validation is covered, not full driver integration constraints.
- Study note: the rounding cases are especially valuable because they capture fixed-point corner cases that are easy to regress when changing scaling math.
