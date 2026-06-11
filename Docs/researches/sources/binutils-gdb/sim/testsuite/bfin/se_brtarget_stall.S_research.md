# Research: sources/binutils-gdb/sim/testsuite/bfin/se_brtarget_stall.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_brtarget_stall.S`
Purpose: end-to-end supervisor/interrupt setup for a branch-target stall scenario, with the interesting behavior concentrated in `IGV15_ISR`. The reset path explicitly programs EVT, IMASK, and a data CPLB mapping (`DCPLB_DATA0`, `DCPLB_ADDR0`, `DMEM_CONTROL`) so addresses like `0x00f00100`/`0x00f00200` are valid, then `IGV15_ISR` executes `JUMP.S`, long NOP spacing, stack writes, and a second short branch around `RTI` to stress branch resolution in exception flow. Dependencies are `std.inc`, `selfcheck.inc`, and many MMR constants; study risk is that the test mostly asserts “no crash / reaches `USER_CODE`”, so the exact microarchitectural condition is encoded structurally rather than by explicit register checks.
