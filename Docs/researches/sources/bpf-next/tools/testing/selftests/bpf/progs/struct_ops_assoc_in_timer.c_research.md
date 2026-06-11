# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_assoc_in_timer.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_assoc_in_timer.c`
Extends struct-ops association testing into timer callbacks. `test_1` arms a `bpf_timer`, `timer_cb()` re-enters the association kfunc while `recur` tracks recursion depth, and globals record callback activity; the study point is whether association context survives asynchronous execution via `bpf_timer_set_callback()`.
