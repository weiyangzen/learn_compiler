# Research: sources/binutils-gdb/gas/testsuite/gas/mips/li.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/li.s`
Purpose: compact regression test for integer `li` macro expansion over small, signed-boundary, and multi-instruction constants. Important values are `0`, `1`, `0x8000`, `-0x8000`, `0x10000`, and `0x1a5a5`; risk is only in constant-splitting rules and disassembly visibility.
