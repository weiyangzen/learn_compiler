# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp.h`
Purpose: internal HDCP module header defining state IDs, transition-input/message structs, state/context containers, helper inlines, and cross-file prototypes.

Important symbols/configuration: `mod_hdcp_transition_input_hdcp1/2`, `mod_hdcp_message_hdcp1/2`, `mod_hdcp_connection`, `mod_hdcp_authentication`, `mod_hdcp_state`, top-level `struct mod_hdcp`, all HDCP1/2 and DP state enums, helpers for mode/state classification, callback/watchdog output helpers, display-topology helpers, and prototypes for execution/transition/DDC/PSP/log functions.

Dependencies/integration: includes public `mod_hdcp.h`, logging support, and DRM DP/HDCP helper headers. This is the internal contract tying all HDCP source files together.

Risks: large internal state blob with many plain `uint8_t` result flags; state IDs are numeric ranges relied on by helper predicates; some helper behavior is subtle, e.g. `set_state_id` also stops previous timers.

Study notes: use this as the state-machine map. The ranges define whether a current state is HDCP1, HDCP1-DP, HDCP2, or HDCP2-DP.
