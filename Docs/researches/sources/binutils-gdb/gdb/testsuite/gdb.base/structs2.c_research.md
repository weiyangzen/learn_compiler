# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/structs2.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/structs2.c`
Purpose: register-parameter struct/debug test for small integer types. `main` calls `param_reg` twice with positive/negative values, `bkpt` marks progress, and `param_reg` rewrites its register parameters around calls to `dummy()`. Study note: useful for checking how GDB displays/modifies register-passed narrow integers.
