# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-3.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-3.s`
Purpose: tests literal pool generation for `l32r` from data symbol `a`. Important symbols: `.data` symbol `a`, `.word 0x12345678`, `.text l32r a2, a`. Dependencies/integration: validates auto literal/pcrel handling from a data-section address. Risks/study: compact target-symbol literal-load case.
