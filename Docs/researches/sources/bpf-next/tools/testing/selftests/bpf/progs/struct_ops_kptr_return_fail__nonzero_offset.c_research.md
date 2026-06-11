# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return_fail__nonzero_offset.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return_fail__nonzero_offset.c`
Negative test for returning a modified referenced pointer (`&task->jobctl`). This captures the invariant that trusted return pointers must be the original base object, not an interior offset.
