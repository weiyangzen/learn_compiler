# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_link.h

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_link.h`
- Purpose: exported DP link state, constants, and helper APIs.
- Important symbols/configuration: defines `struct msm_dp_link_info`, `msm_dp_link_test_video`, `msm_dp_link_test_audio`, `msm_dp_link_phy_params`, and top-level `struct msm_dp_link`; constants include `DS_PORT_STATUS_CHANGED`, `DP_TEST_BIT_DEPTH_UNKNOWN`, `DP_MAX_NUM_DP_LANES`, and `DP_TRAIN_LEVEL_MAX`.
- Dependencies/integration: included by panel/display code so those layers can consume parsed sink requests, negotiated link parameters, and lane mapping.
- Risks: `struct msm_dp_link` is mutable shared state across training, testing, and runtime HPD handling; callers need to respect ownership patterns established in `dp_link.c`.
- Study notes: the inline `msm_dp_link_bit_depth_to_bpp()` and the exported APIs show which test-mode concepts leak upward into panel and display logic.
