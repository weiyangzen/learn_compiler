# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/class2.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/class2.cc`
Purpose: dynamic-class/base-layout testcase with destructors and typedef’d anonymous base types. Symbols/deps: `A/B/C`, `Dbase` typedef of an anonymous class with a virtual method, `D`, `empty`, and `refer` keepalive helpers. Role/risks/notes: exercises GNU v3 ABI recursion and dynamic type handling; sentinel pointer values like `(A *) ~0UL` are intentional.
