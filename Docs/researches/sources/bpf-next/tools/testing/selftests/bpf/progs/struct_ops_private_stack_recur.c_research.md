# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_private_stack_recur.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_private_stack_recur.c`
Recursion-oriented private-stack test: `test_1` calls `subprog1()` and then `bpf_testmod_ops3_call_test_1()` to re-enter the same callback path. The important risk is stack correctness under recursive trampoline invocation.
