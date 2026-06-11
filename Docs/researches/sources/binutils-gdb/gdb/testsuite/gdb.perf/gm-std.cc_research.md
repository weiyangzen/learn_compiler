# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-std.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-std.cc`
Mock-`std` support TU for gmonster performance tests. In namespace `gm_std`, it defines `ostream cerr`, `init()` binding it to `std::cerr`, and explicit template instantiations for `basic_ostream<char>` and operator `<<`. Depends on real `<iostream>` and `gm-std.h`. Study note: explicit instantiation centralizes heavy template definitions to shape symbol lookup costs.
