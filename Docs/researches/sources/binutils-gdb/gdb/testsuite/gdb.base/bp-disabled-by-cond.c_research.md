# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/bp-disabled-by-cond.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-disabled-by-cond.c`
Purpose: main program for conditional-breakpoint disabling tests around dynamic library loading. Important dependencies are `dlopen/dlsym/dlclose`, `SHLIB_NAME`, and `breakpt`; study note is that the three `breakpt()` calls give distinct phases before, during, and after the library’s lifetime.
