# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-pseudo-unwind.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-pseudo-unwind.c`
C harness for the pseudo-unwind assembly. It declares `uint64_t caller(void)`, captures its result in `main`, and passes it to empty `break_here_c`. Integration role is just to connect the assembly routine to a normal program flow and provide a C breakpoint site. Study point: all interesting semantics live in the paired `.S`.
