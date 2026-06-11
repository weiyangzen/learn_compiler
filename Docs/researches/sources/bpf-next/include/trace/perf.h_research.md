# Research: sources/bpf-next/include/trace/perf.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/perf.h`
- Purpose: adapts generated trace-event classes into perf-event probe callbacks when `CONFIG_PERF_EVENTS` is enabled.
- Important symbols/config: overrides `DECLARE_EVENT_CLASS`/`DECLARE_EVENT_SYSCALL_CLASS` to emit `do_perf_trace_*` and `perf_trace_*`; honors `__perf_count()` and `__perf_task()` side effects; allocates perf buffers with `perf_trace_buf_alloc()` and submits via `perf_trace_run_bpf_submit()`.
- Dependencies/integration: includes stage-6 callback helpers and then re-includes the trace header through `TRACE_INCLUDE`; bridges tracepoints to perf and BPF attachment paths.
- Risks/study notes: preemption handling differs for syscall vs non-syscall classes (`might_fault()` on syscall path); this file is meta-programming glue, so reading it alongside `trace_events.h` is key.
