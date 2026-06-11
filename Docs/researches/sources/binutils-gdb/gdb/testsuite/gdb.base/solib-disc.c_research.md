# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-disc.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-disc.c`
Purpose: shared-library discovery test using runtime loading. `main` opens `SHLIB_NAME` with `dlopen`, resolves `shrfunc`, calls it, then closes the handle; Windows and POSIX loader APIs are abstracted with macros. Study note: this is a standard load/call/unload pattern used to test GDB’s solib notifications.
