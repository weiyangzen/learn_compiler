# Research: sources/bpf-next/include/trace/bpf_probe.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/bpf_probe.h`
- Purpose: tracepoint-to-BPF glue generated during tracepoint definition when `CONFIG_BPF_EVENTS` is enabled. It creates BPF raw tracepoint callback wrappers and compile-time type/layout checks.
- Important symbols/configuration: `__CAST_TO_U64` and `CAST_TO_U64(...)` normalize tracepoint arguments into `u64` slots for `bpf_trace_runN`. `__BPF_DECLARE_TRACE` and `__BPF_DECLARE_TRACE_SYSCALL` generate wrapper callbacks; the syscall form adds `might_fault()`. `__DEFINE_EVENT` and `DEFINE_EVENT_WRITABLE` build `bpf_raw_event_map` entries in `__bpf_raw_tp_map`.
- Dependencies/integration: depends on tracepoint macro environment, `linux/args.h`, and generated `stage6_event_callback.h`. It is included from `define_trace.h` after tracepoint headers are reread, so it participates in the trace-event codegen pipeline.
- Risks/study notes: hard limit of 12 arguments is explicit. Writable tracepoints get a `BUILD_BUG_ON_ZERO` size check against the first argument type, so ABI drift in tracepoint prototypes is intentionally made compile-fatal. Small-struct casting via `memcpy` is subtle and worth checking when tracing non-scalar arguments.
