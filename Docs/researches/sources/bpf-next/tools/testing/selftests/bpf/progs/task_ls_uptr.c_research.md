# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/task_ls_uptr.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/task_ls_uptr.c`
Exercises task storage containing nested user pointers/kptrs. On syscall entry for `target_pid`, it looks up parent task storage, optionally extracts and releases a cgroup kptr, otherwise writes results into user data and nested user data; dependencies include `uptr_test_common.h` and task/cgroup kfuncs, with main study focus on mixed kptr/uptr field access.
