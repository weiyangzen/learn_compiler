# Research: sources/binutils-gdb/sim/testsuite/cris/c/rename2.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/rename2.c`
Negative `rename` test using `NULL` source and destination pointers; expects `EFAULT`, but linker flags intentionally move `.startup` away from address `0` so lazy simulator memory checks can detect null dereferences. Integration role is ABI/simulator fault-detection coverage.
