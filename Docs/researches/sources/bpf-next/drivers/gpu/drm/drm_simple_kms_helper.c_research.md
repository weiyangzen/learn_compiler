# Research: sources/bpf-next/drivers/gpu/drm/drm_simple_kms_helper.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_simple_kms_helper.c`
- Purpose: convenience helpers for very simple KMS/display-pipe drivers that only need one primary plane, one CRTC, and one encoder/connector path.
- Important symbols: `drm_simple_encoder_init()` / `__drmm_simple_encoder_alloc()`; CRTC/plane helper+func tables dispatching into `drm_simple_display_pipe_funcs`; `drm_simple_display_pipe_init()` wires plane, CRTC, encoder, and optional connector; `drm_simple_display_pipe_attach_bridge()` attaches downstream bridges.
- Dependencies/integration/risks: built on atomic helpers, bridge helpers, GEM FB prep fallback, and linear-only modifier support (`DRM_FORMAT_MOD_LINEAR`). Study which callbacks are optional and which silently fall back to generic helpers, especially FB prep/cleanup, state duplication/reset, and vblank hooks. Risk is mostly in driver misuse: unsupported modifiers, missing GEM support for default FB prep, or incomplete callback sets.
