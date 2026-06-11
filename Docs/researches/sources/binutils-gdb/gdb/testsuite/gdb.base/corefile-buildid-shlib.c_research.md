# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-buildid-shlib.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-buildid-shlib.c`
Purpose: intermediary shared object that `dlopen`s another shared object and resolves `crashfunc`. Key symbols/config: `the_shlib = SHLIB_NAME`, `shlib_function()`, Win32 loader shims. Dependencies/integration: runtime loader APIs; used when `corefile-buildid.c` is built with shared mode. Risks/study notes: exits on loader lookup failure, so successful crash path depends on test harness building/naming the nested DSO correctly.
