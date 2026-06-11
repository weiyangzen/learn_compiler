# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind-asm.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind-asm.S`
ARM assembly pseudo-unwind test for VFP callee-saved register `d8`. `callee` saves `d8` with `vpush`, loads a sentinel from `value_callee`, stops at `break_here_asm`, restores `d8`, and returns; `caller` loads `value_caller` into `d8`, calls `callee`, then returns the saved value through `r0`/`r1`. CFI uses standard register names (`d8`). Integration role is validating unwind recovery of caller-visible FP/SIMD register state. Study note: watch the `.cfi_offset d8, -16` contract.
