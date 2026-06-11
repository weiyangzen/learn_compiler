# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_perf_buffer.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_perf_buffer.c`
Classic perf buffer output test: on matching PID, the program writes the current CPU number into a `PERF_EVENT_ARRAY` via `bpf_perf_event_output()`. Important maps are `my_pid_map` and `perf_buf_map`. It exists to validate event delivery path and current-CPU flag use.
