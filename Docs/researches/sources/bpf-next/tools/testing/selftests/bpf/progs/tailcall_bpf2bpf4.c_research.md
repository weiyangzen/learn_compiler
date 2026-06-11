# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf4.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf4.c`
Multi-step BPF-to-BPF tail-call chain with an extra non-tail helper path (`subprog_noise` via `nop_table`). It checks that unrelated helper calls do not break static tail-call patching or count propagation.
