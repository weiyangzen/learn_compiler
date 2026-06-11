# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/mb-ctor.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/mb-ctor.cc`
Purpose: multiple-breakpoint-location testcase in constructors, including virtual-base construction variants. Symbols/deps: `Base`, `Derived`, `DeeplyDerived`, and a deliberately split assignment line in `Derived::Derived(int)`. Role/risks/notes: comments document the expected breakpoint sensitivity on multi-line statements.
