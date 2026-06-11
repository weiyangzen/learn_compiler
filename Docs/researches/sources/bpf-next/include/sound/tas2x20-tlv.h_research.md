# Research: sources/bpf-next/include/sound/tas2x20-tlv.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/tas2x20-tlv.h`
Purpose: TLV metadata and coefficient table for TAS2x20/TAS2118 HDA smart amps. Important symbols are register macros, dB-scale TLVs, and a large fixed-point DVC table; depends on the common TAS register macro. Integration role mirrors the TAS2563 table header, with the same risk that mixer index/value mapping must stay aligned with the driver.
