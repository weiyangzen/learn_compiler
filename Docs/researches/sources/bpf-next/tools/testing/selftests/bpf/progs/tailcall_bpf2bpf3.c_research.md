# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf3.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf3.c`
Stress test for stack accounting around BPF-to-BPF tail calls. `entry()`, `classifier_*()`, and subprograms allocate sizable volatile arrays, call `__sink()`, and use both in-range and out-of-range static indices; this is primarily about verifier stack-depth and tail-call hierarchy handling.
