# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/prologue.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/prologue.c`
Purpose: prologue-skipping and alias-symbol test, providing a leaf function, a normal function, and an alias to the same implementation. Key symbols: `leaf()`, `marker(int)` with optional `asm("marker")` in C++ to stabilize the symbol name, alias declaration `int other(int) __attribute__((alias("marker")));`, and `main()` calling `marker` twice. Dependencies/integration: standalone, but depends on compiler support for GNU alias attributes. Risks/study notes: calling `marker` twice likely helps distinguish first-stop/prologue behavior from subsequent stepping; aliasing is the main ABI/debug-info detail.
