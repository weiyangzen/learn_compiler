# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_nokv.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_nokv.c`
Companion to `test_btf_newkv.c`, but using explicit `key_size`/`value_size` instead of BTF key/value types. Behavior is the same, so the comparison isolates loader/BTF differences rather than program logic.
