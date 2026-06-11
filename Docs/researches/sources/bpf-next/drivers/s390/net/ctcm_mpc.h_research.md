# Research: sources/bpf-next/drivers/s390/net/ctcm_mpc.h

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/ctcm_mpc.h`
- Purpose: declares the MPC protocol ABI and runtime structures shared across the driver and external consumers.
- Important symbols: exported MPC control API declarations; packed wire-format structs `xid2`, `th_header`, `th_addon`, `th_sweep`, `pdu`, and `qllc`; `struct mpcg_info` packages control-packet context for FSM delivery; `struct mpc_group` stores group-wide negotiation, channel counts, outstanding XID counters, sweep state, callbacks, and its own FSM/timer.
- Configuration/protocol constants: `ETH_P_SNA_DIX`, XID options and side IDs, TH flag values such as `TH_HAS_PDU`, `TH_SWEEP_REQ`, `TH_DISCONTACT`, PDU flags such as `PDU_LAST`/`PDU_CNTL`, QLLC command values, and MPC-specific control constants like `MPC_XID_TIMEOUT_VALUE`, `MPC_CHANNEL_ADD`, `XSIDE`, `YSIDE`.
- Dependencies: includes `fsm.h`; relies on `struct channel` from `ctcm_main.h` through forward use inside structs and function signatures.
- Integration role: this is the wire-format and control-structure contract that makes the MPC layer possible; both `ctcm_main.c` and `ctcm_fsms.c` use these definitions to build or parse TH/PDU/XID data.
- Risks: packed layout and constant field sizes make this ABI-sensitive; any change to field order, size, or alignment would alter on-wire behavior; several callbacks use raw function pointers with fixed signatures and no wrapper types.
- Study notes: compare this header directly against `ctcmpc_transmit_skb()` and `ctcmpc_unpack_skb()` to see exactly how the protocol headers are constructed and consumed.
