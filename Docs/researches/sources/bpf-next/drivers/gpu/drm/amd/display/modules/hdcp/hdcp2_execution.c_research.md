# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp2_execution.c

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp2_execution.c`
- Purpose: HDCP 2.x execution layer; runs the concrete operations for each state and fills `mod_hdcp_transition_input_hdcp2` with PASS/FAIL/pending outcomes.
- Important symbols: helpers like `check_hdcp2_capable`, `check_h_prime_available`, `process_rxstatus`, `known_hdcp2_capable_rx`, `locality_check`, `verify_rx_id_list_and_send_ack`, plus top-level dispatchers `mod_hdcp_hdcp2_execution` and `mod_hdcp_hdcp2_dp_execution`.
- Dependencies: uses DDC transport helpers (`mod_hdcp_read_*`, `mod_hdcp_write_*`), PSP crypto/session helpers (`mod_hdcp_hdcp2_*`), transport predicates (`is_dp_hdcp`, `is_dp_mst_hdcp`, `is_hdmi_dvi_sl_hdcp`), and kernel `msleep`.
- Integration role: separates “do the work” from transition policy; transition code later interprets these inputs to schedule retries or advance state.
- Risks/study notes: `process_rxstatus` mutates `event_ctx` (`rx_id_list_ready`) and `rx_id_list_size` as a side effect; locality check blocks with sleeps; HDMI and DP share most flow but differ in message availability semantics, so event handling bugs can be subtle.
