# Research: sources/binutils-gdb/sim/testsuite/pru/lmbd.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/lmbd.s`
Purpose: tests PRU `lmbd` leading-most-bit-detect semantics over 32-bit, 16-bit, and 8-bit operands. Important registers are `r14`-`r17` as canonical patterns and immediate/register third operands (`0`, `1`, `r15`); the fail path is a single label `2:`. Study note: this file is the clearest visible specification here for `lmbd` return conventions on all-zero/all-one-like inputs (`31`/`32` edge cases).
