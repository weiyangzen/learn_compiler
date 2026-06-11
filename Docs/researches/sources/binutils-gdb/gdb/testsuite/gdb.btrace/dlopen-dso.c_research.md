# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/dlopen-dso.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/dlopen-dso.c`
Shared object for btrace dlopen testing, exporting `answer()` that returns 42. Its role is to be loaded by `dlopen.c` so traced execution crosses shared-library boundaries. ABI surface is intentionally just one function.
