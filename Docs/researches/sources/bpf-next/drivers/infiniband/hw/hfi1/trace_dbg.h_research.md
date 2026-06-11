# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace_dbg.h

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_dbg.h`
- Purpose: generic debug trace infrastructure for categorized driver log streams.
- Important symbols: `DECLARE_EVENT_CLASS(hfi1_trace_template)`, `__hfi1_trace_def`, `__hfi1_trace_fn`, and front-end macros `hfi1_cdbg()` / `hfi1_dbg()`. Levels include `AFFINITY`, `PKT`, `PROC`, `SDMA`, `TID`, `MMU`, `IOCTL`, etc.
- Dependencies/integration: relies on Linux tracepoint support and `struct va_format`; concrete function bodies are emitted in `trace.c`. This is the basis for many `trace_hfi1_msg_*` style diagnostics used by `tid_rdma.c`.
- Risks/study notes: varargs trace plumbing is compile-time macro heavy; output can become noisy or truncated for long strings. It is instrumentation, not control flow.
