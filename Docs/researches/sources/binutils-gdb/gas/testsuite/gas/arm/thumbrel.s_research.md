# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumbrel.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumbrel.s`
Small relocation fixture ensuring PC-relative differences against a local Thumb function symbol (`b - a`) are emitted correctly. The important symbol is `b` being explicitly typed `%function`, which affects Thumb-ness and relocation semantics.
