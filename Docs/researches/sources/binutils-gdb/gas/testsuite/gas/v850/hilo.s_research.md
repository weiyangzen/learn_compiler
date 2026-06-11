# Research: sources/binutils-gdb/gas/testsuite/gas/v850/hilo.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/v850/hilo.s`
Purpose: relocation/modifier syntax coverage for `lo`, `hi`, and `hi0`. Important symbols: immediate constant `0xdeadbeef` used through `movea`/`movhi`. Dependencies/integration: validates expression modifier handling before encoding. Risks/study: constant-only case; does not show symbol-based relocation records.
