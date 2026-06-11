# Research: sources/bpf-next/drivers/scsi/scsi_trace.c

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_trace.c`
- Purpose: decodes selected SCSI CDBs into trace-friendly strings for tracepoints.
- Important symbols: parser entry `scsi_trace_parse_cdb()` and opcode/service-action-specific helpers for READ/WRITE 6/10/12/16/32, `UNMAP`, `SERVICE_ACTION_IN_16`, maintenance in/out, ZBC in/out, and `WRITE_ATOMIC_16`.
- Dependencies: `trace_seq`, unaligned big-endian access helpers, and opcode definitions from `<trace/events/scsi.h>` / SCSI headers included there.
- Integration role: used by tracing infrastructure to turn raw CDB bytes into readable fields such as `lba`, `txlen`, `alloc_len`, `protect`, `unmap`, or zone/action information.
- Risks/study notes: unknown opcodes or unsupported service actions degrade to `"UNKNOWN"` or `"-"`, so coverage is selective, not exhaustive. The functions assume the caller supplied a CDB buffer long enough for the decoded fields.
