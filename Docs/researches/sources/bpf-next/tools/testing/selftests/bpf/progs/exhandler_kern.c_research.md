# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/exhandler_kern.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/exhandler_kern.c`
Purpose: exception-handler runtime observation test that intentionally dereferences null task-work state and checks the handler recovered. Important symbols are globals `exception_triggered`, `test_pid`, and `trace_task_newtask()` using `barrier_var()` around `task->task_works` and `work->func`; integration is with fault/exception handling rather than verifier semantics, and the study point is the intentional fault probe plus post-fault validation logic.
