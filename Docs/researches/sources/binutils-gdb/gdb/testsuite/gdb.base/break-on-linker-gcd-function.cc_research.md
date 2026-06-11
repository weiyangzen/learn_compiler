# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/break-on-linker-gcd-function.cc

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-on-linker-gcd-function.cc`
Purpose: testcase for setting a breakpoint on a function likely removed by linker garbage collection. `foo()` is unreferenced except for its comment marker; integration role is verifying GDB behavior when debug info names a function that may not survive linking.
