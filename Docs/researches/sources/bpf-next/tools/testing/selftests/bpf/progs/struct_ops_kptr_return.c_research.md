# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return.c`
Positive verifier/runtime test for struct_ops callbacks returning referenced kptrs. `kptr_return()` either releases the `__ref` task and returns `NULL` or returns the referenced task directly, showing the allowed exit states for ref-returning struct_ops programs.
