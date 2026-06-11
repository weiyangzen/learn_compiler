# Research: sources/binutils-gdb/sim/testsuite/sh/fcmpeq.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fcmpeq.s`
Purpose: tests floating-point equality comparisons in single and double precision. Important symbols are the staged labels proving equal vs unequal cases and mixed use of `single_prec`/`double_prec` to build `2.0`. Risk is that NaN behavior is not covered.
