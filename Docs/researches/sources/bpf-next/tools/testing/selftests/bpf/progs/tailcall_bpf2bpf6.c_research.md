# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf6.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf6.c`
Tests tail calls from a subprogram when the caller stack has a non-8-byte-sized object (`volatile char arr[1]`). The important study point is stack spill/restore correctness across tail-call lowering.
