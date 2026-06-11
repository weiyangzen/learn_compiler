# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters_task.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_task.c`
Purpose: positive task-iterator coverage under RCU. It counts all processes, all threads matching `target_pid`’s TGID, and the current process’s thread set; it also executes clearly invalid `bpf_for_each(task, pos, NULL, ...)` forms where the loop body should never run, using `invalid_cnt` as a guard. Risk focus is correct flag usage and holding RCU across iteration.
