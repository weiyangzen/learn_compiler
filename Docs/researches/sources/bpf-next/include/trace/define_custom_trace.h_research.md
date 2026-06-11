# Research: sources/bpf-next/include/trace/define_custom_trace.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/define_custom_trace.h`
- Purpose: alternate tracepoint codegen wrapper for “custom trace events” gated by `CREATE_CUSTOM_TRACE_EVENTS`.
- Important symbols/configuration: it neutralizes `TRACE_CUSTOM_EVENT` and `DEFINE_CUSTOM_EVENT`, derives `TRACE_INCLUDE_FILE` / `TRACE_INCLUDE_PATH`, forces `TRACE_CUSTOM_MULTI_READ`, rereads the trace header, and conditionally includes `<trace/trace_custom_events.h>` when `TRACEPOINTS_ENABLED`.
- Dependencies/integration: relies on the same include-path convention as normal trace generation but targets custom event macros instead of `TRACE_EVENT`. The final `CREATE_CUSTOM_TRACE_POINTS` define signals that more trace files may still be processed.
- Risks/study notes: this is pure macro plumbing; correctness depends on the including trace header setting the expected macros. Header recursion control and cleanup macros are the main things to verify if custom trace definitions misbehave.
