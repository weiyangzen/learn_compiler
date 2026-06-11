# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-use-cerr.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-use-cerr.cc`
Another gmonster TU, macro-naming an exported function that writes `"Yikes!\n"` to `gm_std::cerr`. Depends on `gm-std.h` and `gm-utils.h`. Study note: the macro-based symbol naming allows multiple shared-library variants.
