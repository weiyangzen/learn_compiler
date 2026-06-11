# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_maybe_null_fail.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_maybe_null_fail.c`
Negative counterpart to the previous file: `task->tgid` is read unconditionally from a maybe-null argument. The linked map field uses `.test_maybe_null`, so the important behavior is verifier rejection of unchecked nullable struct pointers.
