# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-hello.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-hello.cc`
Tiny C++ data TU for “gmonster” symbol/type lookup tests. It defines a namespaced/global `std::string` symbol whose external name is macro-selected by `SHLIB` via `CONCAT2`. Depends on `<string>` and `gm-utils.h`. Integration role is providing a real `std::string` definition for expensive `ptype`/lookup tests.
