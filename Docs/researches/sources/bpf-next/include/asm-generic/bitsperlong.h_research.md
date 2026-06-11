# Research: sources/bpf-next/include/asm-generic/bitsperlong.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitsperlong.h`
- Purpose: defines kernel word-size constants and compile-time consistency checks.
- Key symbols/config: `BITS_PER_LONG`, `BITS_PER_LONG_LONG`, `small_const_nbits()`, checks against `__BITS_PER_LONG`, `sizeof(long)`, and `_Static_assert`.
- Dependencies/integration: pulls UAPI `bitsperlong.h`; fundamental for bitmaps, division helpers, and ABI-sensitive code.
- Risks/study notes: word-size mismatches are deliberately fatal at compile time; one x86-64 consistency check is temporarily disabled, which signals known technical debt.
