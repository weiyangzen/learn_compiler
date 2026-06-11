# Research: sources/bpf-next/drivers/s390/net/ctcm_fsms.h

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/ctcm_fsms.h`
- Purpose: declares the FSM-facing ABI for the CTC/MPC driver: channel events/states, device events/states, MPC group states/events, exported FSM tables, and cross-file action prototypes.
- Important symbols: `enum ctc_ch_events` defines I/O result, unit-check, machine-check, timer, command, and MPC-only events; `enum ctc_ch_states` defines base channel states plus MPC-expanded XID states; `enum dev_states` and `enum dev_events` describe netdevice lifecycle; `enum mpcg_events` and `enum mpcg_states` define the MPC group-level negotiation state machine.
- Configuration/ABI notes: the `*_NR_*` markers are used as FSM dimensions and must remain the last element of their respective ranges; MPC extends the base CTC enums by assigning `CTC_EVENT_SEND_XID = CTC_NR_EVENTS` and `CH_XID0_PENDING = CTC_NR_STATES`, so ordering is part of the contract.
- Dependencies: includes `fsm.h` and `ctcm_main.h`; all arrays named here (`ctc_ch_event_names`, `ctc_ch_state_names`, `dev_state_names`, `dev_event_names`, `ch_fsm`, `ctcmpc_ch_fsm`, `dev_fsm`) are defined in `ctcm_fsms.c`.
- Integration role: central shared vocabulary across `ctcm_main.c`, `ctcm_fsms.c`, and `ctcm_mpc.c`; generic FSM instances are sized and named from these enums and string tables.
- Risks: enum ordering changes would silently corrupt jump-table indexing and string lookups; comments document protocol semantics but code elsewhere assumes exact numeric ranges.
- Study notes: read this file first when navigating the driver; it gives the state-space without requiring the full action implementations.
