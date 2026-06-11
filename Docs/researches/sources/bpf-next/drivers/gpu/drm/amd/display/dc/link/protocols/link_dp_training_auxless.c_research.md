# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_auxless.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_auxless.c`
- Purpose: implements a simplified “skip AUX” training path that only drives hardware patterns and waits fixed training intervals.
- Key symbols: `dp_perform_link_training_skip_aux()`.
- Dependencies: uses generic training setup (`dp_decide_training_settings`, `override_training_settings`) plus PHY programming helpers (`dp_set_hw_training_pattern`, `dp_set_hw_lane_settings`, `dp_set_hw_test_pattern`).
- Integration/risk/study notes: no lane-status reads or sink feedback; success is assumed and always logged as `LINK_TRAINING_SUCCESS`. This is useful for special modes/tests but inherently riskier than normal DP training because it cannot react to receiver requests or failures.
