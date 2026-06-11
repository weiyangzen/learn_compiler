# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_storage_nodeadlock.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_storage_nodeadlock.c`
LSM sleepable test ensuring task-storage get/delete do not report deadlock spuriously under preemption. It is gated by weak `CONFIG_PREEMPTION`, uses one task-storage map, and increments `nr_get_errs`/`nr_del_errs` if helper behavior is wrong.
