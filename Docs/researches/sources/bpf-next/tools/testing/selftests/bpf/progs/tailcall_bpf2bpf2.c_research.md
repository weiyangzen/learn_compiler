# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf2.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf2.c`
BPF-to-BPF tail-call test with legacy packet loads controlling whether index 0 or 1 is used. `classifier_0()` increments `count` and re-enters `subprog_tail()`, so it also probes recursive/limit behavior under helper-mediated packet access.
