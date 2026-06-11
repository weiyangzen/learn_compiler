# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-std.h

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-std.h`
Header declaring a tiny mock `gm_std::basic_ostream`, streaming operator, typedef `ostream`, extern template declarations, extern `cerr`, and `init()`. Depends on `<iostream>`. Integration role is to mimic enough of libstdc++ naming/template structure to stress symbol/type lookup without relying on system `std::cerr` internals.
