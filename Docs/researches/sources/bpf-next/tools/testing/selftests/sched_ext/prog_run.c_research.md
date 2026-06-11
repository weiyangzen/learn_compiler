# Research: sources/bpf-next/tools/testing/selftests/sched_ext/prog_run.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/prog_run.c`
Purpose: harness for the syscall-program SCX kfunc test. Key flow: get FD for `prog_run_syscall`, attach `prog_run_ops`, execute via `bpf_prog_test_run_opts`, spin until UEI updates, assert unregistration by BPF with exit code `0xdeadbeef`. Risks/study notes: assumes UEI `kind` is written last; this ordering contract recurs in other tests.
