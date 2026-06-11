# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/exception.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/exception.cc`
C++ exception-flow test where `bad()` throws, `bar()` and `foo()` propagate, and `test()` catches `...`. `main` calls `test()` twice with breakpoints after the second call and at return, giving branch tracing a chance to capture both exceptional and normal control flow. Dependencies are C++ EH runtime; risk is compiler/runtime-specific trace details.
