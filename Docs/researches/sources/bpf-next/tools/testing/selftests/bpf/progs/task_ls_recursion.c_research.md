# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_ls_recursion.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_ls_recursion.c`
Task-storage recursion/deadlock test with two task-storage maps and an `fentry/bpf_local_storage_update` probe. `on_update` performs nested storage gets and deletes while `on_enter` seeds initial values for `test_pid`; the key risk area is reentrancy and false-positive deadlock detection (`-EBUSY`).
