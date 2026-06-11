# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_overhead.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_overhead.c`
Program-type overhead microbenchmark set for kprobe, kretprobe, raw tracepoint, fentry, and fexit on `__set_task_comm`. Each program does minimal work, usually just returning simple values. Integration-wise this is for comparative overhead measurement, not feature coverage.
