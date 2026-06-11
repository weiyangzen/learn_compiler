# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp2_transition.c

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp2_transition.c`
- Purpose: HDCP 2.2 policy/state-transition layer for HDMI (`H2_*`) and DP (`D2_*`) paths.
- Important symbols: `mod_hdcp_hdcp2_transition`, `mod_hdcp_hdcp2_dp_transition`; adjustment knobs `adjust->hdcp2.disable`, `force_no_stored_km`, `increase_h_prime_timeout`, `use_fw_locality_check`, `use_sw_locality_fallback`, `force_type`.
- Integration role: consumes execution results, sets watchdog/callback delays, switches between stored/no-stored KM flows, handles repeater RX ID list flow, and decides when to fall back or force restart.
- Dependencies: tightly coupled to `mod_hdcp_event_context`, `connection.is_repeater/is_km_stored`, `auth.count.stream_management_retry_count`, and helper routines from the internal HDCP framework.
- Risks/study notes: many protocol decisions are encoded as hard-coded retry windows and counters; fallback from firmware to software locality check and content stream management retries are policy-sensitive areas worth tracing first.
