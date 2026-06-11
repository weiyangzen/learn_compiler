# Research: sources/bpf-next/include/trace/events/host1x.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/host1x.h`
- Purpose: defines ftrace tracepoints for NVIDIA `host1x` channel lifecycle, CDMA command submission, gather buffers, and syncpoint wait/check activity.
- Important symbols: reusable `DECLARE_EVENT_CLASS(host1x)` for simple name-only events; richer `TRACE_EVENT`s like `host1x_cdma_push[_wide|_gather]`, `host1x_channel_submit[_complete|ted]`, and syncpoint events. `host1x_cdma_push_gather` captures a dynamic `u32` array from `cmdbuf+offset`.
- Dependencies/integration: depends on `linux/tracepoint.h`, forward-declared `struct host1x_bo`, and the trace infrastructure pattern with `define_trace.h` outside the guard. Risk/study note: `cmdbuf` is a `void *` and arithmetic on it relies on GNU C semantics; copied gather contents and raw pointers are debug-oriented, not stable ABI.
