# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-multi-inferior-sleep.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-multi-inferior-sleep.c`
Purpose: passive child program for multi-inferior `vfork` tests. Important symbols: single `sleep(30)` in `main`. Dependencies/role: gives GDB time to manage multiple inferiors after an exec/fork event. Risks/study notes: intentionally inert.
