# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddsub.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddsub.s`
Large positive matrix for vector `vadd`/`vsub` across integer and float element types, both `q,q,q` and `q,q,r` forms, plus `vpst` predicated variants. The macros are the key machinery; study notes are that some MVE arithmetic permits a scalar GPR third operand and that predication is via `t/e`, not IT.
