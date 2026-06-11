# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_detection.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_detection.c`
- Purpose: main link/sink detection state machine for physical, DP, eDP, dongle, MST, EDID, HDCP, and capability-verification flows.
- Important symbols: `link_detect_connection_type`, `detect_link_and_local_sink`, `detect_dp`, `discover_dp_mst_topology`, `verify_link_capability`, `link_add_remote_sink`, `link_remove_remote_sink`, and HDCP helpers.
- Dependencies: broadest file in this subset; it calls into DDC/DDC-over-AUX, DPCD, HPD, DP capability/training/DPIA helpers, DM helpers for EDID/MST/HDCP, and link encoder alt-mode checks.
- Integration role: owns transition between disconnected/connected states, populates `local_sink`, updates DPCD/EDID-derived state, and decides whether to hand off to MST topology management.
- Risks: large function surface with many protocol-specific branches and policy flags. There are many stateful side effects on `link` fields (`type`, `dpcd_caps`, `wa_flags`, `verified_link_cap`, `local_sink`) and several early returns that must preserve reference counts.
- Study notes: the core flow is `link_detect()` -> `detect_link_and_local_sink()` -> optional `verify_link_capability()` -> optional MST delegation. Read with an eye on connector type, endpoint type, and detect reason, since those three axes drive most branching.
