# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_local_storage_exit_creds.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_local_storage_exit_creds.c`
Tests task-storage behavior from `fentry/exit_creds`. It counts runs and whether `bpf_task_storage_get(..., BPF_LOCAL_STORAGE_GET_F_CREATE)` returns a valid pointer during task credential teardown, so the main study point is late-lifecycle task-storage availability.
