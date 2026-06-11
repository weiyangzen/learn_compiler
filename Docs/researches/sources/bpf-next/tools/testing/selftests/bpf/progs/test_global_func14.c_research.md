# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func14.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func14.c`
Forward-declared-struct negative test: `foo()` accepts `struct S *` but `struct S` is never defined, so the verifier cannot determine pointee size. The expected failure message is the contract. It exists to prove global-subprog typing needs concrete sizes for reference types.
