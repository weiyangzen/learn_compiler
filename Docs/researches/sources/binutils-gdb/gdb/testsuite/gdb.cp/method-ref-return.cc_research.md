# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/method-ref-return.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/method-ref-return.cc`
Purpose: regression for accessing members and methods through a returned reference. Symbols/deps: `foo`, `bar::get_foo() -> const foo&`, and a breakpoint on `ref.m_a`. Role/risks/notes: simple but directly targets reference semantics.
