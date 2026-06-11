# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func12.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func12.c`
This expects verifier rejection for `mem_or_null` access rules around subprogram arguments. `foo()` dereferences its argument unconditionally, while the caller builds a stack object and calls it in a context that triggers strict pointer-state analysis. The study note is that the selftest is about verifier state propagation, not C-level nullability.
