# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/weakundef-1b.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/weakundef-1b.s`
Purpose: `_start` loads weak undefined `bar@GOTPCREL` and defined `foo@GOTPCREL`. Integration role is contrasting GOT entries for unresolved weak vs normal defined symbol. Study note: both references in one file make output comparison easy.
