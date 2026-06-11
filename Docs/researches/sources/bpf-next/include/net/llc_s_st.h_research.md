# Research: sources/bpf-next/include/net/llc_s_st.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_s_st.h`
- Purpose: declares SAP FSM transition and state-table structures plus the external state table.
- Important symbols: `LLC_NR_SAP_STATES`, `struct llc_sap_state_trans`, `struct llc_sap_state`, `llc_sap_state_table`.
- Dependencies: SAP action and event headers.
- Integration role: schema for the simpler SAP-level finite-state machine that governs activation/deactivation and type-1 service operations.
- Risks: as with the connection FSM, behavior depends entirely on external table contents not shown here; the small state count suggests compact logic but also makes any numbering mismatch more dangerous.
- Study notes: this is the minimal table-driven wrapper around the SAP event/action model.
