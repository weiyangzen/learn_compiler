# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/mov2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/mov2.s`
Purpose: same symbol set as `mov1.s` but with `@GOTPCREL+1` addends. Integration role is addend-sensitive relaxation testing. Risk/study note: nonzero addends often block or alter GOTPCREL optimizations.
