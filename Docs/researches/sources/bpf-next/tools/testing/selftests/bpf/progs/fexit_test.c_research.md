# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_test.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_test.c`
Purpose: baseline fexit tracing ABI tests across multiple signatures. Important symbols are result globals `test1_result`..`test8_result` and entrypoints `test1`..`test8`; integration is the direct fexit mirror of `fentry_test.c`, focusing on return-value propagation and pointer/null handling.
