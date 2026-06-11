# Research: sources/bpf-next/net/llc/llc_s_st.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_s_st.c`
- Purpose: declarative SAP FSM tables for inactive/active SAP behavior.
- Important symbols: `llc_sap_inactive_state_transitions[]`, `llc_sap_active_state_transitions[]`, sentinel `llc_sap_state_trans_end`, and exported `llc_sap_state_table[]`.
- Dependencies: consumes the matcher functions in `llc_s_ev.c` and action callbacks in `llc_s_ac.c`.
- Integration role: compact definition of SAP behavior used by `llc_sap.c`.
- Risks/study notes: much simpler than the LLC2 connection FSM, but still order-sensitive because `llc_find_sap_trans()` linearly scans until the sentinel. Only two states are modeled here, so most upper behavior is carried by actions rather than state complexity.
