# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall5.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall5.c`
Another dynamic-index variant, but the index is derived from constant comparisons on `selector`. It checks whether simple branch-derived indices still behave correctly through ordinary `bpf_tail_call()`.
