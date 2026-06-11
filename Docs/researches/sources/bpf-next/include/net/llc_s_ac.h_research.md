# Research: sources/bpf-next/include/net/llc_s_ac.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_s_ac.h`
- Purpose: declares SAP-state-machine action IDs and prototypes for connectionless LLC SAP actions.
- Important symbols: `SAP_ACT_*` constants, `llc_sap_action_t`, and action prototypes for unitdata, XID, TEST, and status reporting.
- Dependencies: only forward declarations for `llc_sap` and `sk_buff`.
- Integration role: action arrays in `llc_s_st.h` reference these functions to implement SAP-level state transitions distinct from connection-level LLC type 2 handling.
- Risks: same manual numeric-ID maintenance issue as the connection action header; the action namespace is smaller but still table-coupled.
- Study notes: this is the SAP-level analogue of `llc_c_ac.h`, covering mostly UI/XID/TEST behaviors rather than sliding-window connection control.
