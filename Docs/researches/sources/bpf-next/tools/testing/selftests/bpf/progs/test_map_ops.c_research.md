# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_ops.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_ops.c`
Collection of simple programs each exercising one map operation: update, delete, push, pop, peek, and `bpf_for_each_map_elem()`. Important maps are `hash_map`, `stack_map`, and `array_map`, while global `err` captures helper return codes. It integrates as a thin helper API contract test, including the failure case with nonzero flags to `for_each`.
