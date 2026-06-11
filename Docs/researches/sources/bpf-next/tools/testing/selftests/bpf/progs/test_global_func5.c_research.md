# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func5.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func5.c`
Negative type-mismatch test for context arguments passed through global subprograms. `f2()` passes `(void *)&val` where `f3()` expects `struct __sk_buff *`, so the verifier should reject it with “expects pointer to ctx”. Study this as context-pointer provenance enforcement.
