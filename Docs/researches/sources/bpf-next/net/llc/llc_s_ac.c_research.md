# Research: sources/bpf-next/net/llc/llc_s_ac.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_s_ac.c`
- Purpose: SAP state-machine action implementations for UI/XID/TEST handling.
- Important symbols: receive-side indication actions (`llc_sap_action_unitdata_ind()`, `llc_sap_action_xid_ind()`, `llc_sap_action_test_ind()`), transmit actions for UI/XID/TEST command/response PDUs, and helper `llc_prepare_and_xmit()`.
- Dependencies: uses `llc_sap_ev()` metadata, LLC header/PDU builders, `llc_alloc_frame()` from `llc_sap.c`, and `llc_mac_hdr_init()` for L2 encapsulation.
- Integration role: execution half of the SAP FSM declared in `llc_s_st.c`.
- Risks/study notes: `llc_prepare_and_xmit()` transmits a clone and leaves the original skb for state-machine cleanup; that avoids double-free but means action callers must not assume the passed skb is the on-wire skb. TEST/XID responses reconstruct addresses from the inbound PDU rather than reusing event metadata.
