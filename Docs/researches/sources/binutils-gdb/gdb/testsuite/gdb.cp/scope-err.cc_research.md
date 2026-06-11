# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/scope-err.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/scope-err.cc`
Purpose: tiny local-scope fixture for scope lookup/error reporting. `myfunction` introduces local `i` and a breakpoint site; `main` intentionally uses uninitialized `a` as call input, but runtime correctness is irrelevant. Risk: undefined input value exists, but the test only needs symbol scope and stepping.
