# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp1_transition.c

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp1_transition.c`
- Purpose: HDCP 1.4 transition logic for both HDMI-style (`H1_*`) and DP (`D1_*`) state machines; consumes already-executed step results in `mod_hdcp_transition_input_hdcp1` and emits timers/state changes in `mod_hdcp_output`.
- Important symbols: `mod_hdcp_hdcp1_transition`, `mod_hdcp_hdcp1_dp_transition`, `current_state`, `set_state_id`, `callback_in_ms`, `set_watchdog_in_ms`, `fail_and_restart_in_ms`, `increment_stay_counter`, `set_auth_complete`; link policy flags live in `connection.link.adjust.hdcp1`.
- Integration role: this is the control-plane layer above execution/DDC/PSP helpers; it decides retry timing, repeater branching, when encryption/auth is considered complete, and when HDCP1 should be disabled or postponed.
- Risks/study notes: behavior is timing-heavy and spec-comment driven; many hard-coded delays (`300`, `500`, `1000`, `5000` ms) and DP/HDMI divergence paths make regressions likely if retry semantics or `stay_count` handling change.
