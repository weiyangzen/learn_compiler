# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_newkv.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_newkv.c`
Simple BTF-key/value map test. `btf_map` declares `__type(key, int)` and `__type(value, struct ipv_counts)`, and the noinline call chain eventually increments `v6`; this is useful as a baseline for BTF-enabled map declarations.
