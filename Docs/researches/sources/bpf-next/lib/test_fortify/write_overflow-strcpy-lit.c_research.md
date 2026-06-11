# Research: sources/bpf-next/lib/test_fortify/write_overflow-strcpy-lit.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/write_overflow-strcpy-lit.c`
- Purpose: fortify testcase for `strcpy` with a too-large string literal.
- Important symbols: `TEST` is `strcpy(small, LITERAL_LARGE)`.
- Dependencies/config: literal constants from `test_fortify.h`.
- Integration role: covers constant-string overflow detection.
- Risks/study notes: distinct from array-source `strcpy` because the compiler can reason directly about literal length.
