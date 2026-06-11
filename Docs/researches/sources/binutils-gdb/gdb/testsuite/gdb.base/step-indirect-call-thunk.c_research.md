# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-indirect-call-thunk.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-indirect-call-thunk.c`
Purpose: step-through indirect call thunk test. `thrice(int (*op)(int), int x)` calls function pointer `op` three times, `inc` increments by one, and `main` computes `thrice(inc, 40)`. Study note: line comments (`inc.1`, `thrice.2`, etc.) give precise step expectations around indirect calls.
