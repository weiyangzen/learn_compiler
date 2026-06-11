# Research: sources/bpf-next/include/net/llc_sap.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_sap.h`
- Purpose: utility/prototype header for SAP-level frame allocation, primitive saving, return-path handling, and TEST/XID packet emission.
- Important symbols: `llc_sap_rtn_pdu`, `llc_save_primitive`, `llc_alloc_frame`, `llc_build_and_send_test_pkt`, `llc_build_and_send_xid_pkt`.
- Dependencies: basic types plus forward declarations for SAP/socket/device/skb objects.
- Integration role: helper surface used by SAP action implementations to allocate and transmit management frames or preserve primitive context.
- Risks: little type information beyond prototypes, so ownership and skb lifetime rules must be learned from implementations elsewhere.
- Study notes: this file is a narrow support interface; it complements `llc_s_ac.h` rather than defining new state concepts.
