# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func11.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func11.c`
Negative test for passing a context pointer where a plain memory pointer is expected. `foo()` expects `const struct S *`, while the caller casts `skb` to `void *` and passes it. Integration-wise it validates global-subprog argument type enforcement with the expected verifier error string.
