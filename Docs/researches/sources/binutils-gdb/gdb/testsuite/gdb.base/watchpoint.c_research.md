# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint.c`
Large legacy watchpoint exercise file covering globals, struct fields through pointers, locals/statics, recursion, buffer accesses, pointer changes, and helper markers (`marker1`..`marker6`). Important symbols include `ptr1->val` scenarios, `func2`/`func3`/`func4`/`func5`/`func6`/`func7`, and comments explaining why marker functions exist to stabilize breakpoint placement and line ownership. Integration role is broad watchpoint regression coverage; risk is complexity, especially around scope changes and same-line multiple side effects.
