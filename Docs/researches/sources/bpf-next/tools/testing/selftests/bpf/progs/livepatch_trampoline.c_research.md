# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/livepatch_trampoline.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/livepatch_trampoline.c`
Purpose: minimal fentry/fexit smoke test against `cmdline_proc_show`, gated by `my_pid`. It sets `fentry_hit` and `fexit_hit` when the traced task executes the function. Study note: this is specifically aimed at livepatch trampoline interaction with tracing programs.
