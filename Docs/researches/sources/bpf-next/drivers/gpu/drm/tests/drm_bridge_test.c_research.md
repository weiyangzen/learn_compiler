# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_bridge_test.c

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_bridge_test.c`
- Purpose: KUnit tests for DRM bridge helper behavior, including current-state lookup, reset/power-cycle behavior, and `devm_drm_bridge_alloc()` lifetime.
- Important symbols:
  - Synthetic bridge wrapper: `drm_bridge_priv`, `bridge_to_priv()`
  - Atomic vs legacy bridge funcs: `drm_test_bridge_atomic_funcs`, `drm_test_bridge_legacy_funcs`
  - Harness: `drm_bridge_init_priv`, `drm_test_bridge_init()`
  - Test groups: `drm_test_drm_bridge_get_current_state_*`, `drm_test_drm_bridge_helper_reset_crtc_*`, `drm_test_drm_bridge_alloc_*`
- Dependencies: bridge core/helper APIs, bridge connector API, atomic state helpers, KUnit DRM helpers.
- Integration role: exercises generic bridge semantics relied on by bridge and encoder drivers without requiring hardware.
- Risks:
  - Tests are behaviorally rich but topology-simple; multi-bridge chains and real hardware timing are outside scope.
  - Legacy bridge current-state test intentionally skips locking because non-atomic bridges lack initialized `base.lock`.
- Study notes:
  - Useful contrast between legacy `.enable/.disable` and atomic `.atomic_enable/.atomic_disable`.
  - Demonstrates KUnit action wrappers for automatic bridge removal.
