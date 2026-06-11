# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_hierarchy2.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_hierarchy2.c`
Uses `__auxiliary` programs pre-populated into a prog array and separate subprograms `subprog_tail0/1`. The main program expects combined return `33`, effectively encoding that both `classifier_0` and `classifier_1` ran once; the file studies hierarchical static resolution with auxiliary programs.
