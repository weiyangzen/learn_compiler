# Research: sources/bpf-next/net/llc/llc_s_ev.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_s_ev.c`
- Purpose: SAP event predicates. Each function is a boolean-style matcher returning `0` on match and `1` otherwise.
- Important symbols: primitive matchers like `llc_sap_ev_unitdata_req()`, `llc_sap_ev_xid_req()`, `llc_sap_ev_test_req()`, and PDU matchers like `llc_sap_ev_rx_ui()`, `llc_sap_ev_rx_xid_{c,r}()`, `llc_sap_ev_rx_test_{c,r}()`.
- Dependencies: reads `struct llc_sap_state_ev` from skb control data and LLC control fields through `llc_pdu_un_hdr()` plus command/response macros.
- Integration role: matching layer used by `llc_find_sap_trans()` in `llc_sap.c` and by the declarative tables in `llc_s_st.c`.
- Risks/study notes: return convention is inverted relative to common C predicates. Event correctness depends on callers setting `ev->type`, `prim`, and `prim_type` consistently before dispatch.
