# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall1.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall1.c`
Static-tail-call patching smoke test. It defines three trivial classifiers and an `entry()` program with repeated `bpf_tail_call_static()` sites for indices 0, 1, and 2 to ensure all call locations are patched consistently.
