# Research: sources/bpf-next/drivers/s390/net/ctcm_mpc.c

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/ctcm_mpc.c`
- Purpose: implements the MPC/SNA-specific extension layer: exported control API for consumers, MPC group FSM, XID negotiation, PDU/TH receive processing, sweep handling, and discontact/error recovery.
- Important symbols: exported entry points `ctc_mpc_alloc_channel()`, `ctc_mpc_establish_connectivity()`, `ctc_mpc_dealloc_ch()`, and `ctc_mpc_flow_control()` expose a higher-level control API; `ctcmpc_unpack_skb()` parses MPC TH/PDU framing and control packets; `ctcmpc_bh()` is the receive tasklet; `ctcmpc_init_mpc_group()` builds `struct mpc_group`; `mpcg_fsm[]` plus actions such as `mpc_action_go_ready()`, `mpc_action_go_inop()`, `mpc_action_doxid0()`, `mpc_action_doxid7()`, `mpc_action_rcvd_xid0()`, and `mpc_action_rcvd_xid7()` drive XID handshakes.
- Protocol definitions in use: static `init_xid`, `thnorm`, and `thdummy` are the base negotiation templates; `mpc_validate_xid()` compares direction, flags, IDs, and buffer lengths, and selects XSIDE/YSIDE based on adjacent/sender ID ordering.
- Dependencies: uses `ctcm_main.h`, `ctcm_mpc.h`, and `ctcm_fsms.h`; assumes channel/device FSMs from `ctcm_fsms.c` will call group helpers at precise points; receives packets via channel tasklets scheduled in `ctcm_fsms.c` and transmit setup from `ctcm_main.c`.
- Integration role: adds a second control plane on top of the basic CTC driver. Device/channel FSMs bring paths up; this file then negotiates group readiness and frames/deframes the higher-level MPC transport.
- Risks: MPC state is split between per-channel FSM state, per-device FSM state, and group FSM state, making race analysis difficult; many callbacks and recovery paths null or reuse function pointers and shared skb templates; flow-control and out-of-sequence handling can escalate to `MPCG_EVENT_INOP`, so transient ordering problems can cause full group resets.
- Study notes: trace the negotiation in layers: `mpc_channel_action()` activates `CH_XID0_PENDING`, channel ATTN/FINSTAT events in `ctcm_fsms.c` feed `MPCG_EVENT_XID*`, then `mpc_group_ready()` transitions the group to data mode and primes RX/TX idle states.
