# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-invalidate-shlib-lib.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-invalidate-shlib-lib.c`
Shared-library half of varobj invalidation tests, defining `struct bar`, global `global_shlib_var`, and `foo()` with local `local_var`. It provides both global and stack-resident data in a DSO so MI can observe varobj lifetime across library unload.
