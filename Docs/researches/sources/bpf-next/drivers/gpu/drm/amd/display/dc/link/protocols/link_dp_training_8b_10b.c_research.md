# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_8b_10b.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_8b_10b.c`
- Purpose: implements AMD DC’s standard DisplayPort 8b/10b training policy: choose timing/patterns, pick LTTPR mode, run clock recovery (CR) and channel equalization (EQ), and handle repeater-by-repeater training.
- Key symbols: `decide_8b_10b_training_settings()`, `dp_decide_8b_10b_lttpr_mode()`, `perform_8b_10b_clock_recovery_sequence()`, `perform_8b_10b_channel_equalization_sequence()`, `dp_perform_8b_10b_link_training()`. AUX read interval helpers convert DPCD timing fields into microsecond waits.
- Dependencies: heavy use of shared DP helpers from `link_dpcd.h`, `link_dp_phy.h`, and capability queries (`dp_is_lttpr_present`, `decide_*_training_pattern`, `dp_get_lane_status_and_lane_adjust`, `dp_decide_lane_settings`, `repeater_training_done`).
- Integration/risk/study notes: central control loop for non-DPIA DP training. It mixes 8b/10b and some 128b/132b timing cases in helpers, so encoding-format gates matter. Retry behavior is safety-critical: CR stops on max swing or repeated identical requests, while EQ can downgrade failures into `EQ_FAIL_CR_PARTIAL`. Vendor interop paths exist (`lttpr_early_tps2`, VBIOS LTTPR policy), so regressions here would likely appear only on specific retimers/dongles.
