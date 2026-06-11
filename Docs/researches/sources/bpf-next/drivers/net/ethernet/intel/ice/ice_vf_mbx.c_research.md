# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_mbx.c

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_mbx.c`
- Purpose: VF mailbox transport helpers plus malicious-VF mailbox flood detection state machine.
- Important symbols: `ice_aq_send_msg_to_vf` wraps the AQ send opcode; `ice_conv_link_speed_to_virtchnl` maps hardware speed encoding to virtchnl-visible values; `ice_mbx_vf_state_handler` drives the snapshot/traverse/detect state machine; `ice_mbx_vf_clear_cnt_e830` and `ice_mbx_vf_dec_trig_e830` manage E830 in-flight mailbox counters.
- Dependencies: admin queue/control queue types, mailbox queue state in `struct ice_hw`, and per-VF tracking nodes in `struct ice_mbx_vf_info`.
- Integration role: this code backs PF<->VF messaging and provides rate-based abuse detection based on a static snapshot of pending mailbox entries during interrupt handling.
- Risks: the detection algorithm is stateful and requires callers to reset snapshot/VF tracking at the right times; otherwise counts can drift. Threshold/watermark validation is strict and returns `-EINVAL` early. The “first report only” behavior means later repeated abuse is intentionally suppressed unless the VF state is cleared.
- Study notes: the algorithm is easier to follow as three states: `NEW_SNAPSHOT` captures bounds, `TRAVERSE` just walks, `DETECT` increments per-VF counters and reports once `ICE_ASYNC_VF_MSG_THRESHOLD` is reached.
