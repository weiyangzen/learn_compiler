# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/prelink-lib.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/prelink-lib.c`
Purpose: shared-library side of a prelink/relocation test, exposing data and higher-order function signatures to exercise symbol/address resolution across DSOs. Key symbols: global `copyreloc = 1`, `g(void (*p)(void))`, `f(void (*p)(void))`, and `h()` returning a pointer to `f`. Dependencies/integration: linked against `prelink.c`, which references `copyreloc` and calls the function returned by `h()`. Risks/study notes: `g` lacks an explicit return on an `int` function and `f(0)` ultimately calls a null function pointer in the main program, so runtime safety is not the goal; the test is about relocations, function-pointer identity, and copy reloc handling.
