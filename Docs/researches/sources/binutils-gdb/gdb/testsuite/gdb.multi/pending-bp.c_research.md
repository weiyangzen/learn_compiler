# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/pending-bp.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/pending-bp.c`
Dynamic-library pending-breakpoint target with explicit pre/post load and close markers. Important symbols are `breakpt`, volatile globals `global_counter` and `call_count`, `dlopen`/`dlsym`/`dlclose` workflow using `SHLIB_NAME`, and the counted loop calling `foo`. Depends on `dlfcn` and `abort`. Study point is breakpoint lifecycle as symbols appear, are called, and disappear.
