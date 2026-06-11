# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf1.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf1.c`
Tests static tail calls issued from a BPF-to-BPF subprogram (`subprog_tail`) as well as directly from `entry()`. The important role is validating patching and execution when tail calls sit below the entry frame.
