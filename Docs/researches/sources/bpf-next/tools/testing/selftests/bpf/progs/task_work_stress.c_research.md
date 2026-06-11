# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_work_stress.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_work_stress.c`
Stress test for concurrent task-work scheduling and deletion over `ENTRIES` hash slots. `schedule_task_work()` probabilistically allocates or reuses a slot and records schedule success/error counters, while `delete_task_work()` removes random slots; the callback just bumps `callback_success`, so this file studies churn and race-tolerance.
