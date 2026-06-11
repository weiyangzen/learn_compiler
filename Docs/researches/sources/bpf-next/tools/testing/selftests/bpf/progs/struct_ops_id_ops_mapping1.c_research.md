# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_id_ops_mapping1.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_id_ops_mapping1.c`
Tests ID-based struct_ops association using macro-wrapped `bpf_kfunc_multi_st_ops_test_1(args, st_ops_id)`. It mirrors the earlier association test but adds global `st_ops_id` as the mapping selector; `MAP1_MAGIC` and `test_err` validate correct dispatch.
