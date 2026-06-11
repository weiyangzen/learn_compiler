# Research: sources/binutils-gdb/ld/testsuite/ld-or1k/offsets1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-or1k/offsets1.s`
Defines large `x` then 100 repeated `movhi ha(x+i)` / `sw lo(x+i)` stores. Purpose is many `ha/lo` offset relocations over increasing addends. Study carry behavior.
