# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/opaque-type.cc

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/opaque-type.cc`
C++ opaque-type test with forward-declared `struct osalEventMonitor`, global pointer `value`, and trivial `main`. Integration role is showing an incomplete type that is never defined in this TU; study note: only pointer use is legal, which is exactly the intended debug case.
