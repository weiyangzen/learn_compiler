# Research: sources/binutils-gdb/sim/testsuite/bfin/double_prec_mult.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/double_prec_mult.s`
Purpose: implement an integer 32x32 multiply and return the upper 32 bits of the 64-bit product using partial 16x16 multiplies. The important sequence is `A1 = R0.H * R1.L`, `A0 = R0.L * R1.L (FU)`, a few aligned adds/shifts, then `A0 += R0.H * R1.H (IS)` with `R7 = A0.w` stored to `output`. Integration role: algorithmic DSP regression for multiply, carries, and shifts; only the first four outputs are checked even though ten inputs are processed.
