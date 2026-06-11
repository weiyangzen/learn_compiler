# Research: sources/binutils-gdb/gas/testsuite/gas/cris/push-err-2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/push-err-2.s`
Purpose: same negative test for the `common_v10_v32` compatibility subset, where legacy push/pop macros must also stay disabled. This ensures subset mode does not silently re-enable pre-v32 conveniences. Study note: arch-subset behavior matters as much as pure-v32 here.
