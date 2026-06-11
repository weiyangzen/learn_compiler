# Research: sources/binutils-gdb/gas/testsuite/gas/cris/nosep.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/nosep.s`
Purpose: parser test that `;` is not treated as an instruction separator in CRIS syntax. `moveq 0,r2;nop` should stay one malformed line, followed by `di`. Study note: complements positive separator tests elsewhere.
