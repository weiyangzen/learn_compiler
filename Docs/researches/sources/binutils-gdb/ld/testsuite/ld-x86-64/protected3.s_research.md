# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/protected3.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/protected3.s`
Purpose: protected data `foo = 1`; `bar` loads its GOT entry and then dereferences it. Integration role is testing whether protected data still uses GOT in this context. Study note: two-step load makes GOT mediation explicit.
