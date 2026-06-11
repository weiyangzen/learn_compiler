# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_raw_tp_test_run.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_raw_tp_test_run.c`
Raw tracepoint test-run selftest that increments `count`, optionally records the executing CPU, and returns a sum when synthetic arguments match magic constants. Important globals are `count` and `on_cpu`. It is aimed at `bpf_prog_test_run` behavior for raw tracepoints.
