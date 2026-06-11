# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/exceptprint.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/exceptprint.cc`
Purpose: exception-payload printing testcase. Symbols/deps: templates `throwit`/`rethrowit`, struct `maude`, and `main()` rethrowing string, int, object, and object-reference cases. Role/risks/notes: catch bodies intentionally ignore payloads so the debugger must recover them from EH state.
