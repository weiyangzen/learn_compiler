# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-child.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-child.c`
Purpose: shared `forkoff` implementation for tests that expect watchpoints to survive/transfer when following the child side of `fork`. Important symbols: `usr1_got`, `handler_usr1`, `forkoff`, `marker`, optional `THREAD` path. Dependencies/role: depends on `watchpoint-fork.h` globals like `var`, `thread`, and `step`; parent signals child on success so the child knows whether it should now hit the watched location. Risks/study notes: mixes signals, fork, and optionally threads; race handling is explicit and central to the test.
