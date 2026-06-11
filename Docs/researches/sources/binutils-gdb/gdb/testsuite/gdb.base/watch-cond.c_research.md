# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watch-cond.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-cond.c`
Infinite-loop watchpoint driver featuring `global`, `global2`, `func`, and `func2`. It first mutates state outside the loop, then repeatedly calls `func(&q)`, giving the harness changing locals and globals for conditional watch expressions. Risk is intentional nontermination, so the test depends on debugger control rather than program exit.
