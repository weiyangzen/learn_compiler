# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/empty-inline-cxx.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/empty-inline-cxx.cc`
C++ testcase for empty/small inline frame handling. `breakpt` is forced out-of-line with `ATTRIBUTE_NOCLONE`, `ptr::get_myclass()` is a single-line inline accessor, `intermediate` calls through it, and `MyClass::call()` hosts the final breakpoint. Depends on `attributes.h`, heap allocation, and C++ method inlining. Study note: line placement is carefully normalized to avoid DWARF pointing inconsistently at `{` vs body.
