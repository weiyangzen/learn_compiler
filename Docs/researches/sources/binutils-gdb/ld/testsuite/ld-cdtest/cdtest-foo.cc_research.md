# Research: sources/binutils-gdb/ld/testsuite/ld-cdtest/cdtest-foo.cc

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-cdtest/cdtest-foo.cc`
Purpose: implementation of verbose `Foo` class with static counter, copy/assign/dtor logging, and `init_foo` trap. Role: core instrumentation for C++ constructor/destructor/linker-init regression tests; risk is behavior depends on runtime init ordering, which is exactly what the test probes.
