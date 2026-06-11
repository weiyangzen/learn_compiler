# Research: sources/bpf-next/tools/perf/tests/is_printable_array.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/is_printable_array.c`
- Purpose: unit test for `is_printable_array()` string/binary discrimination.
- Key symbols: test matrix covers NUL-terminated printable strings, zero-length edge cases, `NULL`, and embedded nonprintable bytes before/after otherwise printable content.
- Dependencies/integration: only touches `print_binary.h` helper behavior and the generic test harness.
- Risks/study notes: semantics are intentionally strict: `"krava"` with `sizeof-1` is expected non-printable because the terminating NUL is part of the contract.
