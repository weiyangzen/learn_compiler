# Research: sources/binutils-gdb/ld/testsuite/ld-misc/just-symbols-1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-misc/just-symbols-1.s`
Data object defines `bar`, stores address of external `foo`, then `.org 0x10`. Companion consumer for just-symbols linking. Risk: relocation against symbol-only input.
