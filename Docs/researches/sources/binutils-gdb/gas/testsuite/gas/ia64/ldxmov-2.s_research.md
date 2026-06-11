# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/ldxmov-2.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/ldxmov-2.s`
Another `ld8.mov` test, this time mixing `.explicit`, stops, and immediate reuse of destination registers to stress hazards/fixups around `foo#`. The visible symbols are `foo#` references only; integration is with both relocation handling and DV scheduling around `ld8.mov`. Study note: unlike `ldxmov-1.s`, this file cares about bundle timing too.
