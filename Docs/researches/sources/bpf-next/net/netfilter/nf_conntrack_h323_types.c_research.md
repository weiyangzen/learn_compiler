# Research: sources/bpf-next/net/netfilter/nf_conntrack_h323_types.c

Source group: `group-004108-673b06336b20`
Grouped report: `Docs/researches/groups/group-004108-673b06336b20_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_h323_types.c`
- Purpose: generated ASN.1 decode metadata for H.323/H.225/H.245/RAS messages, expressed as large `static const struct field_t[]` tables rather than procedural parsers.
- Important symbols/config: schema tables such as `_TransportAddress`, `_H245_TransportAddress`, `_OpenLogicalChannel`, `_H323_UU_PDU`, `_MultimediaSystemControlMessage`, and `_RasMessage`; field flags like `DECODE`, `SKIP`, `STOP`, `OPEN`, `EXT`, and `OPT`; heavy use of `offsetof(...)` to map decoded fields into C structs.
- Dependencies: parser runtime types/macros (`struct field_t`, `FNAME`, token kinds like `SEQ`, `CHOICE`, `SEQOF`, `OCTSTR`, etc.) and the H.323 struct definitions whose layouts must match these `offsetof` values exactly.
- Integration role: supplies the decode descriptions that the main helper’s `DecodeQ931`, `DecodeRasMessage`, and `DecodeMultimediaSystemControlMessage` functions use to populate only the address/control fields needed for conntrack decisions.
- Risks: very ABI/layout-sensitive because offsets are compiled against C struct definitions; many branches are marked `SKIP`/`STOP`, so newer or less relevant protocol fields are intentionally ignored; generated tables are hard to audit manually, making subtle decode-selection mistakes easy to miss.
- Study notes: focus on entries marked `DECODE`, not the full schema. The helper-visible data path centers on `TransportAddress`, `H245_TransportAddress`, `OpenLogicalChannel`, `*_UUIE`, `Admission*`, `Registration*`, `Location*`, and `InfoRequestResponse`.
