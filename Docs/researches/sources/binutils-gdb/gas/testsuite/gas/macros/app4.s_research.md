# Research: sources/binutils-gdb/gas/testsuite/gas/macros/app4.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/app4.s`
Include-driven APP/NO_APP test: defines macro `foo`, includes `app4b.s`, then emits `label_a` and `label_b`. Dependency on `app4b.s` is explicit and central. Integration role is verifying preprocessing mode and conditionals survive across include boundaries.
