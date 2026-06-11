# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrmlaldavh-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrmlaldavh-bad.s`
Large reject-list for `vrmlaldavh`-family and related long/half multiply-accumulate and subtractive reducers, stressing type legality, bad GPR-pair choices, `sp/pc`, and illegal predication. These are complex scalar-result instructions with many easily confused variants, so this file serves as the main negative oracle.
