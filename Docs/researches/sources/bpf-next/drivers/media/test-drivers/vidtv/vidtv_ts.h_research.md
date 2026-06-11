# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_ts.h

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_ts.h`
- Purpose: defines TS constants (`TS_PACKET_LEN`, `TS_SYNC_BYTE`, fill byte, PID limits), packed TS/adaptation header structs, and the argument structs for null/PCR packet writers.
- Risks/study notes: this header is the boundary between higher-level PSI/PES code and raw TS framing; bitfield layouts are compiler-sensitive, so the paired `.c` code always uses whole-struct copies rather than field-by-field byte emission.
