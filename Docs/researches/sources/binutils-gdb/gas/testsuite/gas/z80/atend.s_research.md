# Research: sources/binutils-gdb/gas/testsuite/gas/z80/atend.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/atend.s`
Purpose: tests `equ` symbol definition after use and `END` handling. Important symbols: `offsetAtStart`, forward `offsetAtEnd`, `LD A,(IX + offsetAtEnd)`, trailing `END`. Dependencies/integration: checks symbol resolution order and expression handling at end of source. Risks/study: good parser/resolution edge case.
