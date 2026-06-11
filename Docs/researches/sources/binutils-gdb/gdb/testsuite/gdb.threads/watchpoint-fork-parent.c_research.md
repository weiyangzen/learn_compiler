# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-parent.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-parent.c`
Purpose: `forkoff` implementation for tests following the parent side of `fork`. Important symbols: `forkoff`, `var++`, `marker`, `wait`. Dependencies/role: parent waits for child exit and then reaches the watchpoint site that should still be armed. Risks/study notes: child deliberately must not trigger the retained watchpoint; debug-only sleeps reduce output races.
