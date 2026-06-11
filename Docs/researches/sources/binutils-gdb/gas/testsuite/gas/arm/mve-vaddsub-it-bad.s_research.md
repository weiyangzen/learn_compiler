# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddsub-it-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddsub-it-bad.s`
Negative IT-block test for scalar `vadd`/`vsub` forms using mismatched suffixes and illegal vector-lane forms in classic IT. The file exists because scalar floating add/sub share naming with MVE vector mnemonics, so parser disambiguation is fragile.
