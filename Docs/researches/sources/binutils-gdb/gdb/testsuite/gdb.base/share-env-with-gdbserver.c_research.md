# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/share-env-with-gdbserver.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/share-env-with-gdbserver.c`
Purpose: test environment sharing to gdbserver. `my_getenv` wraps `getenv`, `main` allocates a byte to keep `malloc` linked, reads `GDB_TEST_VAR`, prints success/failure, frees memory, and stops at a marked return. Study note: wrapper indirection exists specifically so GDB can call a non-optimized symbol.
