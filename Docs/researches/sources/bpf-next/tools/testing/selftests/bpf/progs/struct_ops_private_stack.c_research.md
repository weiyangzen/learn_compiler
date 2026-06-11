# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_private_stack.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_private_stack.c`
Positive test for private stack handling across struct_ops callbacks and subprograms. `test_1` and `test_2` allocate different stack sizes, call shared `subprog1/subprog2`, and invoke a ksym callback between them; the study point is safe isolation of stack frames across trampoline entry points.
