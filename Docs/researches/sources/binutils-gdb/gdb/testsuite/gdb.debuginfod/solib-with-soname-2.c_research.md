# Research: sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-soname-2.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-soname-2.c`
Purpose: executable side of the SONAME test. It uses `dlopen` on mutable global `libname = "libfoo_2.so"`, calls extern `foo()`, then `dlclose`s. Study note: the comment says the `.exp` file rewrites `libname`, so this source is intentionally parameterized by the harness.
