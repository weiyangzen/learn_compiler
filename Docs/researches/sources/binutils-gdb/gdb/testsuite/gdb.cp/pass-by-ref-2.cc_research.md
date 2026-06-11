# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/pass-by-ref-2.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pass-by-ref-2.cc`
Purpose: extensive ABI classification testcase for pass-by-value vs pass-by-reference in debugger calls. Symbols/deps: many classes chosen for copy ctor, move ctor, deleted dtor, slicing, arrays, and virtual dispatch, plus `cbv*` functions and global instances. Role/risks/notes: comments document which calls are legal/illegal; it is a concentrated survey of “trivial enough to pass by value?” edge cases.
