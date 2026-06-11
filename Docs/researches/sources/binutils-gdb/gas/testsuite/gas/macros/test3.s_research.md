# Research: sources/binutils-gdb/gas/testsuite/gas/macros/test3.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/test3.s`
Verifies `.exitm` stops expansion before later tokens are parsed: macro `m` emits its first argument, exits, and never reaches the second argument `.garbage`. Integration role is early-return behavior inside macros. This is a good minimal reference for control-flow semantics in macro bodies.
