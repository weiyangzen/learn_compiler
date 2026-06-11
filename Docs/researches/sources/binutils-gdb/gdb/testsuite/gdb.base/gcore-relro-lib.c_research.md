# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gcore-relro-lib.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gcore-relro-lib.c`
Defines empty `lib(void)` for RELRO/shared-library `gcore` tests. Its value is symbolic presence in a separate DSO; risk is only possible inlining/removal if build flags differed.
