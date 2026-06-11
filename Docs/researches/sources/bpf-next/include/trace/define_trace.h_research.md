# Research: sources/bpf-next/include/trace/define_trace.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/define_trace.h`
- Purpose: standard Linux tracepoint instantiation wrapper. When `CREATE_TRACE_POINTS` is defined in one TU, this header turns declarative `TRACE_EVENT` macros into actual `DEFINE_TRACE*` instances and associated helpers.
- Important symbols/configuration: it remaps `TRACE_EVENT`, `DEFINE_EVENT`, `DECLARE_TRACE`, syscall/event variants, and optional Rust trace helper generation. It computes `TRACE_INCLUDE_FILE` / `TRACE_INCLUDE_PATH`, rereads the event header with `TRACE_HEADER_MULTI_READ`, then includes `<trace/trace_events.h>`, `<trace/perf.h>`, and `<trace/bpf_probe.h>` under `TRACEPOINTS_ENABLED`.
- Dependencies/integration: central part of the kernel trace event build pipeline; all event headers in this manifest end with `#include <trace/define_trace.h>`.
- Risks/study notes: ordering is critical. Event headers must keep declarations inside include guards and the final include outside them. The header also temporarily redefines macros and later cleans them up, so mismatched custom macro state can cause opaque build failures.
