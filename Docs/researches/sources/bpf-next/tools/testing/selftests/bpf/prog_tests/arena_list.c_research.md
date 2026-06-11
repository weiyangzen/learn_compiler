# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/arena_list.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/arena_list.c`
Userspace harness for arena-backed linked-list tests. It uses a userspace `struct elem` view over arena nodes, computes `list_sum()` by traversing arena memory, then validates BPF add/delete programs under sleepable and non-sleepable modes. Dependencies are `bpf_arena_list.h`, `arena_list.skel.h`, and arena skeleton BSS/arena state. Risk is again layout coupling: userspace assumes the arena node layout matches what BPF wrote.
