# Research: sources/bpf-next/include/net/llc_c_ac.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_c_ac.h`
- Purpose: declares LLC connection-state-machine action IDs and action/timer callback prototypes for LLC type 2 connection handling.
- Important symbols: the large `LLC_CONN_AC_*` numeric action namespace, `llc_conn_action_t`, action functions for sending PDUs, updating flags/state variables, and timer callbacks like `llc_conn_ack_tmr_cb`.
- Dependencies: only forward declarations plus `linux/types.h`; actual semantics depend on `struct sock`, `struct sk_buff`, and timer users elsewhere.
- Integration role: action tables in `llc_c_st.h` reference these callbacks to execute protocol behavior during state transitions.
- Risks: the action ID table is sparse and manually maintained; numeric drift against transition tables would be hard to detect from the type system. There is also legacy naming inconsistency (`rst`, `disc`, `upd`, `send_ack`) that makes table reading slower.
- Study notes: treat this as the “verb catalog” for the LLC connection FSM. The prototypes reveal the protocol surface: timers, sequence variables (`Vr`, `Vs`), busy/retry flags, and many PDU variants.
