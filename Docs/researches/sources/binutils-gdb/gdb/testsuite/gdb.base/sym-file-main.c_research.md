# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/sym-file-main.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sym-file-main.c`
Purpose: driver for runtime symbol-file add/remove tests. It loads `SHLIB_NAME` with the custom loader, gets the text address, calls no-op hooks `gdb_add_symbol_file`/`gdb_remove_symbol_file`, resolves and calls `bar` and `foo`, unloads, reloads, then resolves and calls `baz`; integration depends on `sym-file-loader.h`. Study note: the fake GDB hook functions exist solely so the test harness can set breakpoints/calls there.
