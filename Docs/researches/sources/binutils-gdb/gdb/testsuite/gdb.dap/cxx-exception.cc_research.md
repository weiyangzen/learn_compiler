# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/cxx-exception.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/cxx-exception.cc`
Purpose: C++ exception propagation and rethrow fixture for DAP. `do_throw` throws an `int`, nested `try`/`catch` in `main` catches, calls `catcher`, and rethrows. Study note: the value type is intentionally simple so exception-event handling, not object layout, is under test.
