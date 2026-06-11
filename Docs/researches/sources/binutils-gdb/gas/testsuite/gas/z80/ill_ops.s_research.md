# Research: sources/binutils-gdb/gas/testsuite/gas/z80/ill_ops.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/ill_ops.s`
Purpose: negative matrix for invalid load operand combinations. Important symbols: `.bss` symbol `var`; invalid loads involving `(var)`, `(bc)`, `(de)`, immediate/memory mixups. Dependencies/integration: validates operand-class checking, not mnemonic recognition. Risks/study: good source when auditing error paths for `ld`.
