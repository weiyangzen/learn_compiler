# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/trace.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace.h`
- Purpose: umbrella include for all rdmavt tracepoint families.
- Important symbols: `RDI_DEV_ENTRY`/`RDI_DEV_ASSIGN` helpers standardize device-name fields across events.
- Dependencies: includes `trace_rvt.h`, `trace_qp.h`, `trace_tx.h`, `trace_mr.h`, `trace_cq.h`, `trace_rc.h`.
- Integration role: lets core modules include one header and use all trace events.
- Risks: macro namespace is shared across trace headers; ordering matters.
- Study notes: good top-level map of tracing coverage areas.
