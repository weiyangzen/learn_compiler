# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_kern_overflow.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_kern_overflow.c`
- Purpose: negative load test ensuring `core_kern_overflow_lskel__open_and_load()` fails and returns `NULL`.
- Dependencies/integration: uses `core_kern_overflow.lskel.h`. Risks/study notes: intentionally tiny; this asserts loader-side rejection only, with no finer-grained reason surfaced here.
