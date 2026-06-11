# Research: sources/bpf-next/samples/bpf/trace_event_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/trace_event_user.c`
- Purpose: userspace harness that loads the perf-event tracing sample, attaches it to multiple perf event configurations, generates load, drains trace_pipe in a child, and prints/deletes captured stack aggregates.
- Key pieces: `test_perf_event_all_cpu()` and `test_perf_event_task()` exercise system-wide vs task-bound perf events; `print_stacks()` walks `counts`, looks up stack IDs in `stackmap`, and clears both maps after each run; `generate_load()` uses `dd` to create CPU activity.
- Integration/risk/study notes: depends on `perf-sys.h`, kallsyms helpers, and the kernel object `argv[0]_kern.o`; `print_ksym()` appears to invert the `strstr()` checks, so `sys_read_seen` / `sys_write_seen` tracking is likely wrong and can produce misleading BUG messages; the program also kills the trace-pipe child via `err_exit()` on cleanup.
