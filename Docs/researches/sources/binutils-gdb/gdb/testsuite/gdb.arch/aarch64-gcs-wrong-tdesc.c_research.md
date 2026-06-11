# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-wrong-tdesc.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-wrong-tdesc.c`
Purpose: trivial executable payload for target-description mismatch tests. Important symbol: `main` printing `"Hello, world!\n"`; dependency is only stdio. Integration/risk/study: the file’s value is not in behavior but in being paired with an intentionally wrong tdesc elsewhere; by itself it carries almost no debugger-specific state.
