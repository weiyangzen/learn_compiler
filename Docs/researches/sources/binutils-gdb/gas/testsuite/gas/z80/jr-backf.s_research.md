# Research: sources/binutils-gdb/gas/testsuite/gas/z80/jr-backf.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/jr-backf.s`
Purpose: backward conditional `jr` boundary test. Important symbols: globals `start`, `dest`; gap of `.space 126`, then `jr z,start`. Dependencies/integration: range/encoding check for relative jump. Risks/study: off-by-one useful.
