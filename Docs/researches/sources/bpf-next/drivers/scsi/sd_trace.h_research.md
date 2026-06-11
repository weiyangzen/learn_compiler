# Research: sources/bpf-next/drivers/scsi/sd_trace.h

Source group: `group-003277-a8fac4fe922f`
Grouped report: `Docs/researches/groups/group-003277-a8fac4fe922f_research.md`

## `sources/bpf-next/drivers/scsi/sd_trace.h`
Purpose: defines tracepoints for zoned SCSI disk write-pointer preparation and completion updates.

Important symbols/configuration:
- `TRACE_SYSTEM sd`.
- `TRACE_EVENT(scsi_prepare_zone_append)` records target identity, target LBA, and requested write-pointer offset.
- `TRACE_EVENT(scsi_zone_wp_update)` records target identity, request sector, write-pointer offset, and `good_bytes`.
- `TRACE_INCLUDE_PATH ../../drivers/scsi` and `TRACE_INCLUDE_FILE sd_trace` support generated trace code inclusion.

Dependencies:
- Linux tracepoint infrastructure and `struct scsi_cmnd`.
- Included with `CREATE_TRACE_POINTS` from `sd_zbc.c`.

Integration role:
- Instrumentation for zoned I/O paths; useful for observing zone append preparation and write-pointer cache changes elsewhere in the zoned code.
- No executable logic itself; generates tracepoint definitions.

Risks:
- Trace ABI stability matters for tooling; field names/types are part of what userspace tracing scripts consume.
- This header assumes inclusion conventions are correct; moving it would require matching `TRACE_INCLUDE_PATH`.

Study notes:
- No call sites are visible in the provided subset, but this header is clearly tied to zoned support via `sd_zbc.c`.
