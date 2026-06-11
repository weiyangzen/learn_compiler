# Research: sources/bpf-next/include/trace/events/mce.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/mce.h`
- Purpose: logs machine-check error records with architectural and vendor-specific payload.
- Important symbols: single `mce_record` event, capturing major MCA registers, CPU/socket identifiers, microcode, and a dynamic byte array for `err->vendor`.
- Dependencies/integration: depends on `struct mce_hw_err` and architecture-specific `asm/mce.h`. Risk/study note: this is high-value failure telemetry; field meaning is architecture/vendor specific and some values are only intelligible with MCA documentation.
