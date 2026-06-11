# Research: sources/bpf-next/net/smc/smc_llc.c

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_llc.c`
Purpose: implements SMC-R Link Layer Control: LLC message formats, flow control, add/delete-link sequencing, rkey exchange, test-link keepalive, RX dispatch, and workqueue-based reconfiguration.

Important symbols/config:
- On-wire structs: `smc_llc_hdr`, `smc_llc_msg_*`, `union smc_llc_msg`; v2 extensions explicitly change message sizing and payload layout.
- Flow machinery: `smc_llc_flow_start`, `smc_llc_flow_initiate`, `smc_llc_flow_stop`, `smc_llc_wait`, `smc_llc_qentry`.
- Add/delete link orchestration: `smc_llc_cli_add_link`, `smc_llc_srv_add_link`, `smc_llc_send_delete_link`, `smc_llc_delete_asym_link`.
- Rkey handling: `smc_llc_do_confirm_rkey`, `smc_llc_do_delete_rkey`, remote handlers `smc_llc_rmt_conf_rkey` / `smc_llc_rmt_delete_rkey`.
- Health checking: `smc_llc_testlink_work`.

Dependencies/integration:
- Sits directly on top of `smc_wr` send/receive buffers and `smc_core` link-group state, and drives `smc_ib` QP progression for alternate links.
- It is the control-plane counterpart to data-path CDC/RDMA traffic.

Risks:
- The flow state machine is subtle: local and remote flows, delayed events, response shortcuts, and role-specific behavior all coexist.
- V1 vs V2 framing differs materially; some v2 paths use shared RX buffers and reinterpret payload past `SMC_WR_TX_SIZE`.
- Many error paths intentionally degrade to link delete or full LGR termination; misclassification here affects resilience.

Study notes:
- Read by protocol: enqueue/RX dispatch first, then add-link client/server sequences, then delete-link and rkey flows.
- `smc_llc_protocol_violation()` is the hard-stop path for unexpected messages.
