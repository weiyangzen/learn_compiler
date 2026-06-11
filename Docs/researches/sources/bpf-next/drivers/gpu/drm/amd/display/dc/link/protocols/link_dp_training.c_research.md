# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c`
- Purpose: generic top-level DP training orchestration, shared helpers for 8b/10b and 128b/132b flows, LTTPR configuration, DPCD programming, lane-adjust interpretation, and retry/fallback policy.
- Important symbols: `dp_perform_link_training()` is the central sequence; `perform_link_training_with_retries()` wraps retries and optional fallback; helper set includes `dpcd_set_link_settings()`, `dpcd_set_lt_pattern_and_lane_settings()`, `dp_get_lane_status_and_lane_adjust()`, `override_training_settings()`, `dp_transition_to_video_idle()`, and LTTPR mode configuration.
- Dependencies: subtype trainers (`8b_10b`, `128b_132b`, auxless, DPIA, fixed-VS retimer), PHY helpers, capability/fallback helpers, eDP control, link detection/validation, encoder/resource lookup, and DM helpers.
- Integration role: this file is the coordination layer between policy (`link_dp_capability.c`), hardware programming (`link_dp_phy.c`), and encoding-specific training engines.
- Configuration/workarounds: respects preferred training overrides, forced FFE/drive settings, LTTPR debug overrides, USB4 DPIA special flows, ASSR/panel mode, POST_LT_ADJ_REQ handling, and fallback bandwidth checks against stream timing.
- Risks/study notes: training state mutates both hardware and sink DPCD in tightly ordered steps; some paths retry without fallback, others lower bandwidth; typoed helper name `dp_check_dpcd_reqeust_status` suggests long-lived API compatibility rather than cleanup.
