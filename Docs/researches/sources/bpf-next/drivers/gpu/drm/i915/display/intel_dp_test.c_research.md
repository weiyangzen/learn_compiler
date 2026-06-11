# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_test.c

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_test.c`
- Purpose: implements DP compliance test handling and debugfs exposure for automated link/video/EDID/PHY test workflows.
- Important symbols/config:
  - State reset/request/config hooks: `intel_dp_test_reset()`, `intel_dp_test_request()`, `intel_dp_test_compute_config()`.
  - Autotest handlers: link training, video pattern, EDID read, PHY pattern.
  - PHY pattern application path: `intel_dp_process_phy_request()` and `intel_dp_phy_pattern_update()`.
  - Debugfs files: `i915_dp_test_data`, `i915_dp_test_type`, `i915_dp_test_active`.
- Dependencies:
  - DP DPCD helpers, link-training helpers, MST helper for choosing master transcoder, debugfs, connector iteration, raw EDID access.
- Integration role:
  - Adjusts normal mode selection/link limits to honor compliance-requested rate/lane/bpc.
  - Converts sink DPCD test requests into driver state and, for PHY tests, directly reprograms transmitter test patterns.
  - Exposes current compliance state to userspace through debugfs.
- Risks:
  - Several compliance paths set `test_active` to prevent userspace interference; state reset discipline matters.
  - PHY test path is explicitly “ad-hoc” and not fully integrated with normal modeset flow.
  - Some patterns are hardcoded instead of read from DPCD due to device limitations, so CTS behavior depends on those assumptions.
- Study notes:
  - This file is a good map of how DP CTS hooks into the normal driver pipeline without replacing it entirely.
  - Watch the difference between short-pulse handling (`intel_dp_test_short_pulse`) and full request parsing.
