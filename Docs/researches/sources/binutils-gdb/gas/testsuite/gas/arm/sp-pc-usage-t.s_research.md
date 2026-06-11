# Research: sources/binutils-gdb/gas/testsuite/gas/arm/sp-pc-usage-t.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/sp-pc-usage-t.s`
Large positive Thumb-2 fixture enumerating legal `sp`/`pc` uses in moves, arithmetic, loads/stores, address-generation, and stack adjustments under `.arch armv7-r`. It acts as the “allowed forms” companion to bad-validation tests; study it as a whitelist of special-case register rules from the architecture manual.
