# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func17.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func17.c`
Negative test for passing a pointer to read-only global data into a mutating subprogram. Important symbols are `foo(int *p)`, `barrier_var(p)`, and the `const volatile int i` global cast to `int *`. It integrates as verifier enforcement of writeability on global-data-backed pointers.
