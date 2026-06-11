# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/basics.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/basics.c`
Classic MI stack/frames driver with a chain `callee1` -> `callee2` -> `callee3` -> `callee4`, plus `callme`, `return_1`, and `do_nothing`. It provides distinct argument types, nested calls, and repeated call sites for baseline MI stepping and frame-printing; the global `global_zero` also gives one global symbol.
