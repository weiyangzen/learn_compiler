# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vector.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vector.s`
Purpose: extremely broad acceptance corpus for the T-Head vector ISA, mirroring much of the standard vector grammar but with `th.`-prefixed mnemonics and T-Head-specific configuration like `th.vsetvli ... d4`. It covers vector loads/stores, segmented and fault-only-first forms, integer and FP arithmetic, masks, reductions, moves, slides, gathers, conversions, and aliases. Integration role is the main vendor-vector parser/encoder lockfile; risk is very high because nearly every operand shape and mask form appears. Study note: compare to `vector-insns.s` to see which behaviors are standard vs T-Head-specific naming and operand rules.
