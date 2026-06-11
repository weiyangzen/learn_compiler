# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_kunit_helpers.c

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_kunit_helpers.c`
- Purpose: reusable infrastructure for DRM KUnit tests: mock device allocation, DRM device creation, atomic-state lifecycle management, simple plane/CRTC creation, CRTC-connector enabling, and CEA VIC mode allocation.
- Important symbols: `drm_kunit_helper_alloc_device()`, `__drm_kunit_helper_alloc_drm_device_with_driver()`, `drm_kunit_helper_atomic_state_alloc()`, `drm_kunit_helper_create_primary_plane()`, `drm_kunit_helper_create_crtc()`, `drm_kunit_helper_enable_crtc_connector()`, `drm_kunit_display_mode_from_cea_vic()`.
- Dependencies: KUnit device/resource APIs, DRM managed allocation (`__devm_drm_dev_alloc`, `drmm_*`), DRM atomic helpers, mode helpers, and format constants.
- Integration role: normalizes minimal but valid DRM object graphs so individual tests can focus on behavior instead of setup boilerplate; exported GPL symbols imply other DRM test units link against it.
- Risks: `drm_kunit_helper_create_primary_plane()` ignores the `modifiers` parameter and always passes `default_plane_modifiers`, which is fine for current tests but surprising API behavior; helper commits can return `-EDEADLK`, so callers must restart whole atomic sequences.
- Study note: this file is the backbone for most tests in this subset; understanding its defaults explains why many tests omit explicit plane/crtc callbacks.
