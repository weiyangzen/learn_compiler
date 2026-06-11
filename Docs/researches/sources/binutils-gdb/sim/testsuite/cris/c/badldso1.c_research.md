# Research: sources/binutils-gdb/sim/testsuite/cris/c/badldso1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/badldso1.c`
Negative dynamic-loader test that just includes `hello.c` but expects loader failure via comment metadata (`#xerror`, expected “could not load ELF interpreter”). Integration role is test-harness configuration of a broken runtime environment, not algorithmic logic.
