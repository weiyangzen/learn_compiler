# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_framebuffer_test.c

Source group: `group-001812-a79828006737`
Grouped report: `Docs/researches/groups/group-001812-a79828006737_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_framebuffer_test.c`
- Purpose: table-driven validation of framebuffer creation checks plus lifecycle helpers like init, lookup, cleanup, free, and source-coordinate validation.
- Important symbols:
  - `drm_framebuffer_create_cases[]` is the core matrix covering size limits, handles, pitches, offsets, modifiers, and per-plane consistency for several formats.
  - `struct drm_framebuffer_test_priv` embeds a DRM device and side-channel flags observed by mocks.
  - `fb_create_mock()` marks whether `drm_internal_framebuffer_create()` reached the driver's `fb_create` hook.
  - `drm_framebuffer_check_src_coords_cases[]` exercises overflow-safe source rectangle validation.
- Dependencies/config:
  - Uses DRM mode/framebuffer/fourcc APIs, KUnit device helpers, and internal CRTC headers.
  - Device mode_config min/max sizes and mock config funcs are installed in suite init.
- Integration role:
  - Captures front-end framebuffer validation policy before driver allocation: modifier rules, per-plane zeroing requirements, pitch minima, and bounds checks.
  - Lifecycle tests verify list membership, object IDs, refcount/free callback setup, and lookup semantics.
- Risks/gaps:
  - `fb_create_mock()` always returns `ERR_PTR(-EINVAL)`, so successful validation means “hook was reached,” not that a framebuffer object was fully created.
  - Modifier coverage is selective and format-specific; no driver-specific modifier policy beyond DRM core checks.
  - No concurrency coverage for lookup/free/list mutation.
- Study notes:
  - The creation table is a strong summary of DRM core framebuffer validation rules.
  - `drm_framebuffer_free()` test explicitly shows it unregisters the mode object before calling `fb->funcs->destroy()`.
