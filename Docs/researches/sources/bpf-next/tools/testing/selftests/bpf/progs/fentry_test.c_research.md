# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fentry_test.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fentry_test.c`
Purpose: baseline fentry tracing ABI tests across progressively wider signatures and pointer arguments. Key symbols are `test1`..`test8` with corresponding result globals and local struct `bpf_fentry_test_t`; integration is straightforward trampoline argument verification, with the main study note being how pointer/null and nested-field access are exercised.
