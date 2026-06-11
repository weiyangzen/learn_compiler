# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_fd_query_tp.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_fd_query_tp.c`
- Purpose: analogous `bpf_task_fd_query()` coverage for perf-event tracepoint attachments.
- Important symbols: `test_task_fd_query_tp_core()` resolves tracepoint IDs from tracing fs, configures a perf event, attaches the program with `PERF_EVENT_IOC_SET_BPF`, then queries back the tracepoint name/type.
- Dependencies: `test_tracepoint.bpf.o`, tracing/debugfs event IDs, `perf_event_open`, `bpf_task_fd_query()`.
- Integration role: validates tracepoint-specific fd query metadata for both scheduler and syscall tracepoints.
- Risks/study notes: depends on tracing fs layout and perf-event availability; the `CHECK(err, "perf_event_open", ...)` line reuses `err` instead of checking `pmu_fd`, which is suspicious but surrounding flow still closes/continues based on later state.
