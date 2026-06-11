# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fentry_many_args.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fentry_many_args.c`
Purpose: fentry trampoline argument-marshalling tests for 7- and 11-argument functions. Important symbols are result globals `test1_result`/`test2_result`/`test3_result` and their `BPF_PROG()` entrypoints checking exact values and pointer casts; integration is pure tracing ABI validation, with risk only in signature/layout assumptions.
