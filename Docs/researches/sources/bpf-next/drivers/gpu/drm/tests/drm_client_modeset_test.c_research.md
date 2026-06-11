# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_client_modeset_test.c

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_client_modeset_test.c`
- Purpose: KUnit tests for client modeset command-line mode selection.
- Important symbols:
  - Harness: `drm_client_modeset_test_priv`, `drm_client_modeset_test_init()`
  - Mode provider: `drm_client_modeset_connector_get_modes()`
  - Tests: `drm_test_pick_cmdline_res_1920_1080_60()`, `drm_test_pick_cmdline_named()`
  - Parameter data: `drm_connector_pick_cmdline_mode_tests`
- Dependencies: DRM connector/mode/probe helpers, EDID/mode generation helpers, KUnit.
- Integration role: validates `drm_connector_pick_cmdline_mode()` against both numeric command lines and named analog TV modes.
- Risks:
  - Coverage is selection-focused, not parser-focused; it assumes parser correctness provided elsewhere.
  - File notes it is directly included by `drm_client_modeset.c`, so it intentionally avoids `MODULE_*` macros.
- Study notes: shows how to synthesize mode lists through `.get_modes` and then test pick logic after a normal probe pass.
