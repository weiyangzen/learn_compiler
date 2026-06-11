# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_hierarchy1.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_hierarchy1.c`
Hierarchy test where `entry()` increments `count`, clobbers registers/stack, and calls the same tail-calling subprogram twice. It focuses on state preservation and repeated subprogram-tail-call interactions.
