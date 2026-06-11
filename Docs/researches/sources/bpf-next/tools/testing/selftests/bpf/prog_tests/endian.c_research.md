# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/endian.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/endian.c`
- Purpose: checks BPF endian conversion for runtime inputs and constants. It writes `in16/in32/in64` into BSS, attaches once, then asserts swapped outputs and constant-folded outputs match predefined expected values.
- Dependencies/integration: uses `test_endian.skel.h`. Risks/study notes: simple but precise constant test; failures directly indicate byte-swap codegen or helper macro regressions.
