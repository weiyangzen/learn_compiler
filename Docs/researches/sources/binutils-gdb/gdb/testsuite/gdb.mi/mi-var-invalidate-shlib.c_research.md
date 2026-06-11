# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-invalidate-shlib.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-invalidate-shlib.c`
Main-side invalidation driver loading `SHLIB_PATH`, resolving/calling `foo`, then unloading the library before entering two local-scope functions. Its integration role is testing how MI invalidates or preserves varobjs when shared-library-backed symbols disappear and local scopes change; the main dependency is `dlfcn`.
