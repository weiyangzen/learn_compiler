# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_probe_helper_test.c

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_probe_helper_test.c`
- Purpose: tests TV-mode enumeration logic in `drm_connector_helper_tv_get_modes()` under varying supported mode bitmasks, defaults, and command-line overrides.
- Important symbols: `drm_probe_helper_test_priv`, `drm_probe_helper_test_init()`, `drm_connector_helper_tv_get_modes_test` parameter schema, and `drm_test_connector_helper_tv_get_modes_check()`.
- Dependencies: connector initialization/reset helpers, TV property creation (`drm_mode_create_tv_properties`), connector property attachment, command-line mode state, and analog mode helper functions.
- Integration role: verifies that probed mode ordering and `DRM_MODE_TYPE_PREFERRED` selection align with connector property defaults or explicit cmdline overrides.
- Risks: only PAL/NTSC cases are modeled; broader TV-mode sets or invalid property combinations are not exercised.
- Study note: the test shows that helper output is both mode-list content and preferred-order policy, not just a count of generated modes.
