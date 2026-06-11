# Research: sources/bpf-next/drivers/interconnect/trace.h

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/interconnect/trace.h`
- Purpose: tracepoint definitions for the interconnect framework.
- Important symbols/configuration: `TRACE_SYSTEM interconnect`; `TRACE_EVENT(icc_set_bw, ...)` logs per-node request/aggregate values during path updates; `TRACE_EVENT(icc_set_bw_end, ...)` logs final return status for a path request. Captured fields include path name, requester device name, node name, requested `avg_bw`/`peak_bw`, and node aggregate bandwidth.
- Dependencies: `linux/interconnect.h`, `linux/tracepoint.h`, and the trace generation footer via `<trace/define_trace.h>`.
- Integration role: provides observability around bandwidth programming and aggregation behavior without changing driver logic.
- Risks: `icc_set_bw_end` assumes `p->reqs[0].dev` exists; that is fine if framework invariants hold, but the tracepoint depends on those internals being populated.
- Study notes: useful when correlating a client request with node-level aggregation; `icc_set_bw` is per-node, while `icc_set_bw_end` is per-path completion.
