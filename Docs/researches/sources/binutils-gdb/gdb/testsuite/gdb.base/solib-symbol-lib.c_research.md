# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-symbol-lib.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-symbol-lib.c`
Purpose: library for symbol-resolution tests when names overlap main and DSO. It exports `foo()` and `foo2()` that print library-specific messages via `stdio.h`. Study note: string differences let GDB users confirm which definition was invoked.
