# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall2.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall2.c`
Tail-call chaining and limit test using five slots in one prog array. Programs 0→1→2 form a chain, 3↔4 form a loop candidate, and `entry()` exercises multi-prog updates plus tail-call limit handling.
