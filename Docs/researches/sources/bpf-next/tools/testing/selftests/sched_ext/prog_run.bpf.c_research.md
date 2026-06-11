# Research: sources/bpf-next/tools/testing/selftests/sched_ext/prog_run.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/prog_run.bpf.c`
Purpose: validates that sched_ext kfuncs can be invoked from `BPF_PROG_TYPE_SYSCALL` via `bpf_prog_test_run_opts`. Key symbols: syscall prog `prog_run_syscall()` calling `scx_bpf_create_dsq()` and `scx_bpf_exit()`, plus `prog_run_ops.exit` for UEI recording. Integration: requires an attached scheduler so the syscall program has SCX context. Study note: combines userspace-driven test execution with scheduler-side exit observation.
