# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_cts.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_cts.c`
- Purpose: DisplayPort compliance-test and automated-test support, covering DPCD-driven link retraining, PHY/audio/video test pattern handling, and preferred link/training overrides.
- Important symbols: `dp_handle_automated_test`, `dp_set_test_pattern`, `dp_retrain_link_dp_test`, `dp_test_send_phy_test_pattern`, `dp_set_preferred_link_settings`, `dp_set_preferred_training_settings`.
- Dependencies: broad linkage into link services, DPCD IO, DP training/PHY/capability helpers, DC core state/pipe objects, DMUB hardware lock manager, audio/clock programming paths, and helper callbacks in `dc->hwss` / `link_hwss`.
- Integration role: reacts to sink-issued DP test requests via DPCD registers, mutates link state, programs hardware test patterns, optionally retrains links, and updates stream attributes/infoframes for video compliance patterns.
- Risks/study notes: this file is highly stateful and touches live pipes, DPMS, clocks, DMUB locks, and DPCD side effects; it assumes a valid active `pipe_ctx` for the link; many branches distinguish 8b/10b vs 128b/132b encoding; comments call out known instability for CP2520/HBR2 eye patterns and skip-video-pattern logic is currently ignored in `dp_retrain_link_dp_test`.
