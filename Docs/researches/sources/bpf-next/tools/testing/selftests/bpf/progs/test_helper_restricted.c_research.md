# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_helper_restricted.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_helper_restricted.c`
Matrix test for helper availability restrictions across raw tracepoints, tracepoints, kprobes, and perf events. The key routines are `timer_work()` and `spin_lock_work()`, which exercise timer and spin-lock helpers through array maps. Its role is not program output but load/attach acceptance or rejection depending on program type.
