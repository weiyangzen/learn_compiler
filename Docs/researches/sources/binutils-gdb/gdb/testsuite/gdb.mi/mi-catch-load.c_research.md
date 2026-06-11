# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-catch-load.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-catch-load.c`
Loader-side companion that opens `mi-catch-load-so.so` via `dlopen`/`LoadLibrary`, closes it, and exits. It depends on platform-specific dynamic loading APIs and exists to trigger shared-library load/unload notifications for MI.
