# Research: sources/binutils-gdb/gas/testsuite/gas/v850/hilo2.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/v850/hilo2.s`
Purpose: edge test for `hi(symbol)` handling across a nonzero origin. Important symbols: `.org 0x10000`, `movea hi(blah),r0,r1`, label `blah`. Dependencies/integration: depends on location-counter handling plus modifier evaluation. Risks/study: specifically interesting for high-half extraction when symbol address crosses 16-bit boundaries.
