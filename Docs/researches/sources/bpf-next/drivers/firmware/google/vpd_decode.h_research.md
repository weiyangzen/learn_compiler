# Research: sources/bpf-next/drivers/firmware/google/vpd_decode.h

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/vpd_decode.h`
Purpose: public local declarations for VPD decoding: status codes, type tags, callback prototype, and `vpd_decode_string()`. Integration role: shared interface between `vpd.c` and the decoder. Study note: comments clarify that decoding is incremental via the mutable `consumed` cursor.
