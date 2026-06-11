# Research: sources/bpf-next/include/net/llc_s_ev.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_s_ev.h`
- Purpose: defines SAP FSM event IDs, the skb-carried SAP event payload, and event predicate prototypes.
- Important symbols: `struct llc_sap_state_ev`, `llc_sap_ev()` accessor, event IDs for activation, UI/XID/TEST RX and request paths, and `llc_sap_ev_t`.
- Dependencies: `linux/skbuff.h` and `net/llc.h`.
- Integration role: feeds the SAP state machine declared in `llc_s_st.h`; `skb->cb` again acts as the event transport object.
- Risks: same `skb->cb` ownership fragility as in the connection event path; SAP and connection layers both use control-buffer overlays, so call-path separation must be strict.
- Study notes: compared with the connection FSM, this is much smaller and focused on service access point lifecycle plus type-1 management traffic.
