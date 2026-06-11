# Research: sources/binutils-gdb/gas/testsuite/gas/macros/nesting3.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/nesting3.s`
Tests deferred macro creation: `do_foo` defines macro `foo`, then `func1` invokes `foo`. It ensures a macro created by one expansion is visible to later expansions. Integration role is macro table mutation during assembly.
