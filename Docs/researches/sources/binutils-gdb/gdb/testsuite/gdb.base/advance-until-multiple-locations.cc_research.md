# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/advance-until-multiple-locations.cc

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/advance-until-multiple-locations.cc`
Purpose: C++ testcase for `advance`/`until` behavior with inline functions and overloaded symbols. Important symbols are always-inlined `inline_func`, overloaded `ovld_func`, and `test`; risk under study is ambiguous/multi-location line tables rather than computation.
