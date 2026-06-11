# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-data-2b.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-data-2b.S`
Purpose: assembly translation of the runtime checks from `protected-data-1b.c`, using GOT access for `protected_data_1a` and direct RIP-relative for main-local `protected_data_1b`. Integration role is validating same protected-data rules without compiler-generated code. Risk/study note: differing access sequences make relocation choices visible.
