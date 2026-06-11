# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_plane.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_plane.c`
- Purpose: MDP4 plane implementation: framebuffer prep/cleanup, format handling, scaling/CSc programming, and scanout register updates.
- Important symbols: `mdp4_get_frame_format()` only special-cases tiled `NV12`; `mdp4_plane_mode_set()` programs source/destination geometry, scaling mode/phase steps, format unpacking, optional YUV->RGB CSC, and tile frame size; `mdp4_plane_init()` selects format lists based on `mdp4_pipe_caps()` and registers universal planes.
- Dependencies/integration: Uses MSM framebuffer helpers for IOVA and format metadata, MDP CSC defaults, DRM atomic helpers, and MDP4 register helpers.
- Risks: `mdp4_plane_prepare_fb()` ignores the return value from `drm_gem_plane_helper_prepare_fb()`; atomic check is a stub, so scaling/range failures happen late in `atomic_update`; properties are declared but unimplemented (`install_properties`, `set_property` are XXX stubs).
- Study notes: Scaling unit selection for YUV is heuristic (`FIR`, `PIXEL_RPT`, `MN_PHASE`) and phase step defaults to `0x20000000`; only Samsung 64x32 tile modifier is recognized.
