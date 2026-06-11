# Research: sources/bpf-next/drivers/gpu/drm/drm_colorop.c

Source group: `group-001627-98ed060ed774`
Grouped report: `Docs/researches/groups/group-001627-98ed060ed774_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_colorop.c`
- Purpose: core infrastructure for atomic plane color pipelines built from chained `drm_colorop` objects, intended for userspace that opts into plane color pipeline capability.
- Important symbols/configuration: base initialization happens in `drm_plane_colorop_init()`, which registers a `DRM_MODE_OBJECT_COLOROP`, links it into `dev->mode_config.colorop_list`, assigns an index, and creates immutable `TYPE` and `NEXT` properties plus optional atomic `BYPASS`; type enums cover `1D_CURVE`, `1D_LUT`, `CTM_3X4`, `MULTIPLIER`, and `3D_LUT`.
- Type-specific init helpers: `drm_plane_colorop_curve_1d_init()` validates supported transfer-function bits and creates `CURVE_1D_TYPE`; `drm_plane_colorop_curve_1d_lut_init()` and `drm_plane_colorop_3dlut_init()` create immutable `SIZE`, interpolation enums, and blob-backed `DATA`; `drm_plane_colorop_ctm_3x4_init()` adds `DATA`; `drm_plane_colorop_mult_init()` adds an atomic `MULTIPLIER` range property.
- State management: `drm_atomic_helper_colorop_duplicate_state()` copies state and refcounts the blob; `drm_colorop_atomic_destroy_state()` drops blob refs; `drm_colorop_reset()` allocates zeroed state and defaults `bypass = true`, with default curve type pulled from property defaults if present.
- Lifecycle/integration role: `drm_colorop_cleanup()`, `drm_colorop_destroy()`, and `drm_colorop_pipeline_destroy()` manage teardown; `drm_colorop_set_next_property()` updates both the userspace-visible `NEXT` property and the in-memory `next` pointer, defining pipeline chaining.
- Risks/study notes: many init helpers add the object to global state before later property allocations, and visible code does not perform rollback on mid-init failure; cleanup only removes the list entry, decrements `num_colorop`, and destroys state in the shown code, so callers need to respect the broader DRM mode-object teardown contract outside this file.
