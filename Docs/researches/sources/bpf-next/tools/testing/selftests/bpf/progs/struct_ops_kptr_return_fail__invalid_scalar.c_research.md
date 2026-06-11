# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return_fail__invalid_scalar.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return_fail__invalid_scalar.c`
Negative verifier test: after releasing `task`, the callback returns scalar `1` cast as `struct task_struct *`. `__failure`/`__msg` assert that nonzero scalar returns are rejected for ref-kptr return slots.
