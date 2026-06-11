# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/exe_ctx.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/exe_ctx.c`
- Purpose: validates execution-context detection by pinning the process to CPU 0, attaching `test_ctx`, triggering a BPF program that should cause task, hardirq, and softirq contexts on that CPU, then polling BSS counters until all are nonzero.
- Dependencies/integration: uses `test_ctx.skel.h`, affinity syscalls, and `bpf_prog_test_run_opts()`. Risks/study notes: timing-sensitive polling and CPU-0 availability assumptions can make this flaky on constrained systems.
