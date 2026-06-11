# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_atomic_state_test.c

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_atomic_state_test.c`
- Purpose: KUnit coverage for DRM atomic-state helpers, especially connector-change-triggered modesets and clone-mode validation.
- Important symbols:
  - Test harness: `drm_atomic_test_priv`, `drm_atomic_test_init_drm_components()`, `set_up_atomic_state()`
  - Encoder callback counter: `modeset_counter`, `drm_test_encoder_mode_set()`
  - Tests: `drm_test_check_connector_changed_modeset()`, `drm_test_check_in_clone_mode()`, `drm_test_check_valid_clones()`
  - Parameter data: `drm_clone_mode_test`, `drm_clone_mode_tests`, `drm_valid_clone_mode_tests`
- Dependencies: DRM atomic helpers/UAPI, KUnit DRM helpers, probe helper, modeset acquire/backoff flow.
- Integration role: verifies generic DRM helper behavior that downstream drivers rely on when connectors or encoder masks change.
- Risks:
  - Uses a file-global `modeset_counter`; current tests compare deltas, but global state could complicate future parallelization or additional cases.
  - Test topology is intentionally synthetic: one CRTC, three encoders, two connectors.
- Study notes:
  - Good reference for minimal atomic test setup.
  - Clone-mode validity is modeled entirely through `possible_clones` and `encoder_mask`.
