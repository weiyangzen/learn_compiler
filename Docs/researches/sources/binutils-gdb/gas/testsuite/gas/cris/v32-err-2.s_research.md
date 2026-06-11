# Research: sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-2.s`
Purpose: compatibility-mode negative test showing broken `.word` offset handling is unimplemented in `common_v10_v32`. It reuses the classic `sym1 - sym2` far-table pattern but expects a front-end error rather than a crash. Integration role: graceful failure path.
