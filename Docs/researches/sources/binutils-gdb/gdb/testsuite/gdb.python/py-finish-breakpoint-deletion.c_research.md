# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-deletion.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-deletion.c`
Simple loop/subroutine inferior for finish-breakpoint deletion behavior. `main` calls `subroutine` five times, providing repeated return points so Python-created finish breakpoints can be installed and retired across multiple invocations.
