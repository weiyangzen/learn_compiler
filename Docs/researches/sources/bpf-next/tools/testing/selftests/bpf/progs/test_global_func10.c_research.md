# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func10.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func10.c`
Verifier-negative test for invalid stack read caused by casting a smaller stack object to a larger struct pointer. `foo()` expects `struct Big *`, but `global_func10()` passes a `struct Small *` casted up. It specifically checks interprocedural stack object size tracking.
