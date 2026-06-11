# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/global-var-nested-by-dso-solib1.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/global-var-nested-by-dso-solib1.c`
Defines global `test` and function `c_main` that writes `42`. Integration role is one DSO exporting a same-named global to test nested DSO/global-variable resolution; risk is deliberate symbol-name collision with sibling solib.
