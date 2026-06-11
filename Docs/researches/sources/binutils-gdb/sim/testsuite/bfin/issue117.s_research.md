# Research: sources/binutils-gdb/sim/testsuite/bfin/issue117.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue117.s`
This regression checks `( A0 = R0.L * R1.L ) (S2RND)` rounding on a simple product. With `0x0400 * 0x0010`, the rounded result stored in `R2.L` must be `1`. Integration role: fixed-point rounding correctness for scaled multiply.
