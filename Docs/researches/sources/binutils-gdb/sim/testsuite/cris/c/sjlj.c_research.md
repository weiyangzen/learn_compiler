# Research: sources/binutils-gdb/sim/testsuite/cris/c/sjlj.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sjlj.c`
Tests machine support for `setjmp`/`longjmp`: `setjmp` stores context, `f()` performs `longjmp(b, 42)`, and the program prints `pass` only if control and value are restored correctly. Role is low-level register/stack preservation coverage.
