# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_trace.c

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_trace.c`
- Purpose: tracepoint instantiation unit for RVU AF mailbox/parse tracing.
- Important symbols: `#define CREATE_TRACE_POINTS` before including `rvu_trace.h`, plus exported tracepoint symbols `otx2_msg_alloc`, `otx2_msg_interrupt`, `otx2_msg_process`, `otx2_msg_status`, `otx2_parse_dump`.
- Dependencies: depends entirely on `rvu_trace.h` trace event definitions and Linux tracepoint infrastructure.
- Integration role: provides the single compilation unit that materializes the trace events so other objects can call `trace_otx2_*`.
- Risks: none in logic; this file only wires build-time trace generation.
- Study notes: the exported symbols imply other modules may attach to these tracepoints, not just this driver.
