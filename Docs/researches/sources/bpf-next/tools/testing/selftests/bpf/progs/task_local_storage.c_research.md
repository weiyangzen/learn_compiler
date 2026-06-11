# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_local_storage.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_local_storage.c`
Task-storage functional test across syscall entry/exit and a storage-update fexit hook. `enter_id` is a task-storage map storing a magic value per task, `on_enter`/`on_exit` count mismatches for `target_pid`, and `fexit_update` records helper errors; the role is verifying persistence and update callback behavior.
