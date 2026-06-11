# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_destructive.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_destructive.c`
Purpose: trivial call-through to a destructive test kfunc. Integration role is mostly loader/verifier coverage for destructive kfunc invocation from a TC program. Study note: all semantics live in the external test module, not in this file.
