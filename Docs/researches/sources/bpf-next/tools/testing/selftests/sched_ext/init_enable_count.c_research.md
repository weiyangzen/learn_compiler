# Research: sources/bpf-next/tools/testing/selftests/sched_ext/init_enable_count.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/init_enable_count.c`
Purpose: validates callback counts under global and partial switching by mixing pre-forked tasks, SCHED_EXT children, and SCHED_OTHER children. Important symbols: `run_test(bool global)`, `SCHED_EXT 7`, pipe-synchronized prefork burst, `SCX_OPS_SWITCH_PARTIAL` flag mutation. Dependencies/integration: relies on attach/detach side effects to transition many tasks into SCX and uses `sched_setscheduler()` from children. Risks/study notes: intentionally probabilistic claim that transition count should exceed fork count; comments acknowledge possible but unlikely flakiness from outside system activity.
