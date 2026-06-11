# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/non-trivial-retval.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/non-trivial-retval.cc`
Purpose: non-trivial return-value ABI testcase. Symbols/deps: classes `A/B/B1/C/E/F` chosen for copy-ctor, virtual, virtual-base, or destructor properties, functions `f1/f2/f22/f3/f4/f5`, and breakpoint helper `breakpt()`. Role/risks/notes: each type probes a different “returned by hidden reference or not” boundary.
