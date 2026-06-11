# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_fentry.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_fentry.c`
Simple fentry probe on symbol `subprog_tail` that increments `count`. Its role is observability: verifying that BPF-to-BPF subprograms used in tail-call tests are visible to fentry attachment.
