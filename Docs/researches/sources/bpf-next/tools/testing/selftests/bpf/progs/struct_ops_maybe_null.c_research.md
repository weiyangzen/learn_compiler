# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_maybe_null.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_maybe_null.c`
Positive verifier test for maybe-null struct_ops arguments. `test_maybe_null()` guards `task` before dereferencing `task->tgid`, and `tgid` is the visible side effect confirming that `PTR_MAYBE_NULL` can be stripped by a NULL check.
