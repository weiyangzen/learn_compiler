# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/casts03.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/casts03.cc`
Purpose: parser-confusion regression around the token `decltype`. Symbols/deps: defines a function literally named `decltype(int x)` and calls it from `main()`. Role/risks/notes: the source is deliberately odd so a debugger/parser must distinguish an identifier from the C++ keyword context.
