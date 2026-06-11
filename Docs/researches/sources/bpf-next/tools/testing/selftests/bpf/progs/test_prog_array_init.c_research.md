# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_prog_array_init.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_prog_array_init.c`
Tail-call map static initializer test. The `PROG_ARRAY` map is populated at load time with `tailcall_1` in slot 1, and `entry()` tail-calls into it for the target PID, causing `value = 42`. Its role is to validate BTF/declarative initialization of prog arrays.
