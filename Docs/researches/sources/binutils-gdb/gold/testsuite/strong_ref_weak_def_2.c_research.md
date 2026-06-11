# Research: sources/binutils-gdb/gold/testsuite/strong_ref_weak_def_2.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/strong_ref_weak_def_2.c`
- Purpose: shared-library side defining `weak_def` as a weak function.
- Symbols/config: `__attribute__((weak)) weak_def`. Integration: provider DSO for the binding test. Risk/study: simple definition; interesting part is ELF symbol binding.
