# Research: sources/bpf-next/include/net/llc_pdu.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_pdu.h`
- Purpose: LLC PDU format definitions, bitfield/macros for decoding and constructing UI/XID/TEST/type-2 frames, and inline helpers that manipulate LLC headers in skbs.
- Important symbols: header-length constants; SAP bit masks; PDU-type predicates (`LLC_PDU_TYPE_IS_*`); I/S/U command constants; XID and FRMR field macros; packed structs `llc_pdu_sn`, `llc_pdu_un`, `llc_xid_info`, `llc_frmr_info`; inline builders like `llc_pdu_header_init`, `llc_pdu_init_as_ui_cmd`, `llc_pdu_init_as_xid_cmd/rsp`.
- Dependencies: Ethernet headers and skb header access helpers.
- Integration role: this is the low-level wire-format contract for the LLC stack. Higher LLC SAP/connection actions call these builders and decoders to create or parse actual frames.
- Risks: bitfield macros are old-style and easy to misuse; some boolean macros return inverted-looking `0/1` values rather than pure truthy expressions; `PDU_GET_NEXT_Vr(sn)` uses `& ~LLC_2_SEQ_NBR_MODULO`, which is unusual enough to merit verification when studying sequence arithmetic.
- Study notes: separate the content into three layers: header accessors, type 1 helpers (UI/TEST/XID), and type 2 helpers (I/S/U control and FRMR encoding). This file carries much of the protocol’s ABI-level detail.
