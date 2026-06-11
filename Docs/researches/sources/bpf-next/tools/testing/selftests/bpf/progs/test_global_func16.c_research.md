# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func16.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func16.c`
Positive test proving global subprograms can take pointers to fixed-size arrays (`int (*arr)[10]`). `foo()` conditionally reads `(*arr)[9]`, and the caller passes a stack array. This is narrow verifier acceptance coverage for array-pointer argument typing.
