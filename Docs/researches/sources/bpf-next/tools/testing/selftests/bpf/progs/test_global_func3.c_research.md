# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func3.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func3.c`
Negative test for call-stack depth limit using a chain of nine frames (`global_func3` through `f1`). The `__failure __msg("the call stack of 9 frames")` annotation is the contract with the harness. It exists purely to pin verifier max call-depth behavior.
