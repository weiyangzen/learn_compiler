# Research: sources/bpf-next/include/net/llc_c_st.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_c_st.h`
- Purpose: declares LLC connection FSM states and the transition-table structures binding events, qualifiers, actions, and next states.
- Important symbols: state constants like `LLC_CONN_STATE_NORMAL`, `LLC_CONN_STATE_AWAIT_REJ`, `NO_STATE_CHANGE`; `struct llc_conn_state_trans`; `struct llc_conn_state`; external `llc_conn_state_table[]`.
- Dependencies: directly includes connection action and event headers.
- Integration role: this is the schema for the LLC type 2 protocol engine. Runtime processing in `llc_conn_state_process()` from `llc_conn.h` likely indexes this table.
- Risks: state numbering is protocol-significant and manual; comments classify states as connected/disconnected but enforcement is external. `NBR_CONN_STATES` excludes `OUT_OF_SVC`/sentinel style values from obvious interpretation, so array indexing discipline matters.
- Study notes: this header is compact but important: it shows the implementation is classic table-driven FSM rather than open-coded switch logic.
