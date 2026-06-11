# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_assoc_reuse.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_assoc_reuse.c`
Negative ambiguity case for associated `struct_ops`: the same program `test_1_a` is reused by two `.struct_ops.link` instances. Inside recursive reentry it expects `bpf_kfunc_multi_st_ops_test_1_assoc()` to fail with `-1`, so the file documents that reused callbacks should not have a unique association.
