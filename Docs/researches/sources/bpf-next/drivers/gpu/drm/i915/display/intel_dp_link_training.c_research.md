# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_link_training.c

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_link_training.c`
- Purpose: core DP link training implementation for i915, covering LTTPR detection, 8b/10b and 128b/132b training flows, fallback logic, and debugfs controls.
- Important symbols/config:
  - LTTPR capability management: `intel_dp_init_lttpr_and_dprx_caps()`, `intel_dp_lttpr_transparent_mode_enabled()`.
  - Training state helpers: `intel_dp_get_adjust_train()`, `intel_dp_program_link_training_pattern()`, `intel_dp_set_signal_levels()`.
  - Training engines:
    - 8b/10b: clock recovery + channel equalization on each PHY.
    - 128b/132b: `intel_dp_128b132b_lane_eq()` and `intel_dp_128b132b_lane_cds()`.
  - Top-level sequencing: `intel_dp_start_link_train()` / `intel_dp_stop_link_train()`.
  - Debugfs knobs: force link rate/lane count, force retrain/failure, read max params, retrain-disabled state.
- Dependencies:
  - DRM DP helpers for DPCD status parsing and LTTPR support.
  - Intel encoder callbacks like `set_signal_levels`, `set_link_train`, port/power/hotplug helpers, atomic state retry paths.
  - Platform/version checks drive TPS support, LTTPR probing, UHBR handling, and workaround behavior.
- Integration role:
  - Central DP/eDP training implementation used before active streaming.
  - Feeds link fallback policy into atomic modeset retry machinery.
  - Exposes debugfs interfaces that directly alter training policy/runtime state.
- Risks:
  - Mixed legacy and UHBR training logic is dense; shared state like `train_set[]`, `link.seq_train_failures`, and `use_max_params` affects fallback behavior across retries.
  - LTTPR mode switching is intentionally constrained on active links; misordering can destabilize existing connections.
  - Debugfs writes can force unsupported or fragile configs and may complicate debugging if left set.
- Study notes:
  - Start from `intel_dp_start_link_train()`, then branch into UHBR vs non-UHBR.
  - The fallback path (`intel_dp_get_link_train_fallback_values()` and scheduling retry work) is as important as the training algorithm itself.
