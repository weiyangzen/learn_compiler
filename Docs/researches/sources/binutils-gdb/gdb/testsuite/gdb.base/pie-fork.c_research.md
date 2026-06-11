# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/pie-fork.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/pie-fork.c`
Purpose: simple fork-following test for PIE inferiors, giving GDB time to attach/follow parent or child after `fork()`. Key symbols: `break_here()` with a 30-iteration `sleep(1)` loop and `main()` calling `fork()` before entering that loop. Dependencies/integration: relies on `unistd.h`; the long sleep window is the real test fixture. Risks/study notes: no error checking on `fork()` is fine for a debugger test, but the result is timing-sensitive by design.
