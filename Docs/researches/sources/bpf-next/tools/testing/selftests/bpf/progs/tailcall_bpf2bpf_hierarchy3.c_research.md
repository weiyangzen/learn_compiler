# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_hierarchy3.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_hierarchy3.c`
Variant hierarchy test with two distinct prog arrays (`jmp_table0`, `jmp_table1`) both pointing at `classifier_0`. `classifier_0` tail-calls through both tables, so the main concern is whether call-site/table identity is preserved in static patching and count accounting.
