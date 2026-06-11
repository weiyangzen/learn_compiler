# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tc_bpf2bpf.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tc_bpf2bpf.c`
Minimal `tc` BPF-to-BPF program showing a subprogram (`subprog_tc`) that can mutate packet-data pointers via `bpf_skb_change_proto()`. The integration role is summarization/verifier modeling of pointer-invalidating helpers across subprogram boundaries.
