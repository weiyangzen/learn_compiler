# Research: sources/binutils-gdb/gdb/testsuite/gdb.tui/tui-disasm-long-lines.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tui-disasm-long-lines.c`
Purpose: produces a function with an extremely long identifier to stress TUI disassembly line wrapping. Important symbols/config: macro chain `LONGER_NAME`/`LONGER`, `LONGNAME1..3`, optional `SHORT_IDENTIFIERS`, function `LONGNAME3`. Dependencies/role: long symbol names affect rendered disassembly width, especially on startup when the function is near `main`. Risks/study notes: compile-time macro expansion size is the feature under test.
