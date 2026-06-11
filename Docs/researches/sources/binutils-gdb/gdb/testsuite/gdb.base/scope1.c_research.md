# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/scope1.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/scope1.c`
Purpose: companion translation unit for cross-file scope/static-symbol tests. It defines file statics, function-local statics inside `foo`/`bar`, `init1`, and `usestatics1()`/`useit1()` to keep otherwise-unused symbols alive; it integrates directly with `scope0.c`. Study note: this file mainly checks symbol lookup disambiguation across file scope vs function scope.
