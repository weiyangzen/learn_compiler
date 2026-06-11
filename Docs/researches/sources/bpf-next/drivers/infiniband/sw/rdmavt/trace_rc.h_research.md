# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_rc.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_rc.h`
- Purpose: RC retry-timeout tracepoints.
- Important symbols: `rvt_rc_timeout` event logs QPN plus sender/receiver PSN state.
- Dependencies: QP PSN fields and `RDI_DEV_ENTRY`.
- Integration role: instrumented from `rvt_rc_timeout()` in `qp.c`.
- Risks: snapshot can race with live state changes; intended for diagnosis.
- Study notes: this is the best compact view of RC retry state evolution.
