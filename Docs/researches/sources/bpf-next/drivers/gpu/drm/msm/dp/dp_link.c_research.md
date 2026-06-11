# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_link.c

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_link.c`
- Purpose: sink-request parsing and link-level policy for AUX/DPCD-driven DP training, compliance tests, sink count changes, PSR status, lane-map DT parsing, and power-state management.
- Important symbols/configuration: `msm_dp_link_private` stores AUX, parsed request state, cached link status, and the exported `msm_dp_link`; helpers parse automated test requests (`DP_TEST_*`), timing fields, PHY patterns, audio test parameters, and voltage/pre-emphasis adjustments; `msm_dp_link_process_request()` is the main IRQ-HPD parser.
- Dependencies/integration: relies heavily on `drm_dp_helper` DPCD helpers and validation helpers from `dp_panel.h`; feeds results to display/ctrl/panel code through `msm_dp_link.sink_request`, `test_video`, `test_audio`, `phy_params`, and `link_params`.
- Risks: many code paths intentionally treat “no actionable request” as `-EINVAL`, so callers must distinguish “not applicable” from hard failure. Compliance-test parsing is DPCD-field heavy; malformed sink values can push uncommon code paths.
- Study notes: read `msm_dp_link_process_request()` as a priority ladder: EDID read, downstream-port change, retrain, PHY test, PSR issues, link-status update, then video/audio test fallbacks. The DT lane-map code also matters for ABI-like hardware programming of logical-to-physical lanes.
