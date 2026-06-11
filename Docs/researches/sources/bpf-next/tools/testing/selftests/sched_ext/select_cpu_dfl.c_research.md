# Research: sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl.c`
Purpose: harness for default select_cpu behavior. Key flow: attach scheduler, fork `NUM_CHILDREN=1028`, wait for exit, assert `!saw_local`. Risks/study notes: large child count is used to create many wakeups and maximize default helper exercise.
