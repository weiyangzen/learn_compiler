# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/li.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/li.s`
Purpose: tiny runnable-style sample for `li.w` and `la.local` macro expansion. Important symbols/config: `_start`, syscall numbers/constants, `.rodata` `msg`, and Linux-style `SYS_write`/`SYS_exit` sequence. Dependencies/integration: tests macro lowering plus relocation handling for local addresses. Risks/study notes: despite looking executable, its testsuite value is macro/reloc expansion.
