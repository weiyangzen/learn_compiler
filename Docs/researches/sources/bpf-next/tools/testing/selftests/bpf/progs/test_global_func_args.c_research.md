# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func_args.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func_args.c`
Focused argument semantics test for mutable/volatile struct pointers and pointer-to-pointer nulling, with results captured in the `values` array map. Important symbols are `foo`, `bar`, `baz`, `save_value`, and `global_variable`. It integrates as user-visible evidence that callee-side mutations propagate correctly to stack and global callers.
