# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-watchpoint.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-watchpoint.c`
Tiny watchpoint inferior: `volatile int i` is updated in a simple counted loop. The `volatile` qualifier is the important configuration because it discourages optimization away from watched writes; integration role is to generate repeated watchpoint hits at a predictable source line.
