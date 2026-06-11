# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_alpm.c

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_alpm.c`
- Purpose: computes and programs ALPM (Active Link Power Management) and LOBF (Link Off Between Frames) behavior for eDP/Panel Replay style power savings, with sink enablement, port/transcoder register programming, error polling, and debugfs.
- Important symbols: capability checks `intel_alpm_aux_wake_supported()`, `intel_alpm_aux_less_wake_supported()`, `intel_alpm_is_alpm_aux_less()`; parameter computation `intel_alpm_compute_params()`, `_lnl_compute_alpm_params()`, `_lnl_compute_aux_less_alpm_params()`; LOBF decisions `intel_alpm_lobf_compute_config()`, `_late()`, `intel_alpm_lobf_min_guardband()`; programming `intel_alpm_configure()`, `intel_alpm_port_configure()`, `intel_alpm_enable_sink()`, `intel_alpm_disable()`.
- Dependencies/config: depends on DP DPCD capability bits, PSR/panel replay decisions, VRR timing info, AUX sync length, transcoder/port ALPM registers, and debugfs. Most advanced behavior is gated to `DISPLAY_VER >= 20`.
- Integration role: attaches ALPM state to `intel_crtc_state`, computes wake/guardband line counts from timing/link-rate data, then programs both source-side registers and sink-side DPCD state during eDP enable/disable flows.
- Risks: the timing formulas are hardware-sensitive and line-count bounded; invalid conversions disable the feature. There is a visible possible confusion point in `intel_alpm_lobf_compute_config_late()` where AUX/AUX-less wake selection must match sink capability and state correctly.
- Study notes: the file has two layers: math for wake/guardband/LOBF windows, then programming/debug plumbing. Read the formula comments; they explain the otherwise opaque constants.
