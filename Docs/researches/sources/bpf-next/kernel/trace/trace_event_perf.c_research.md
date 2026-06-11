# Research: sources/bpf-next/kernel/trace/trace_event_perf.c

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_event_perf.c`
- Purpose: integrates trace events with perf, allowing tracepoints, function tracing, kprobes, and uprobes to be exposed as perf events with appropriate permission checks and per-CPU delivery state.
- Important symbols/configuration: `perf_trace_event_perm()` enforces access rules; `perf_trace_event_reg()` / `perf_trace_event_unreg()` manage per-event perf registration and shared per-context buffers (`perf_trace_buf`); `perf_trace_init()` / `perf_trace_destroy()` bind perf events to existing trace events by `event.type`. `perf_trace_buf_alloc()` and `perf_trace_buf_update()` are the low-level record helpers.
- Dependencies: perf core, trace event registry, kprobe/uprobe local-event creators, function tracer, tracepoint synchronization, and per-CPU hlist delivery queues. `CONFIG_FUNCTION_TRACER`, `CONFIG_KPROBE_EVENTS`, and `CONFIG_UPROBE_EVENTS` each enable extra paths.
- Integration role: this is the adapter between perf’s event lifecycle and the tracing subsystem’s registration callbacks (`TRACE_REG_PERF_*`). It also provides the special function-trace perf bridge via `perf_ftrace_event_register()`.
- Risks and study notes: permission logic is a key security boundary: raw trace data generally requires `perf_allow_tracepoint()`, and function-trace sampling disallows user callchains and user stack dumps. Cleanup order matters: unregister first, synchronize, then free per-CPU state. `perf_trace_buf_alloc()` intentionally zeroes the tail to avoid leaking stack bytes to userspace.
