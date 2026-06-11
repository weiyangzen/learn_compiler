# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-dprintf-modified.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-dprintf-modified.c`
Dynamic-loading driver for modified dprintf tests: `main` loads `SHLIB_NAME`, resolves `foo`, calls it, closes the library, and returns an accumulated `val`. Important dependencies are `dlopen`/`dlsym`/`dlclose` or Windows equivalents plus `assert`; the breakpoint is before `dlopen`, and the test surface is debugger reaction to changed shared-library code.
