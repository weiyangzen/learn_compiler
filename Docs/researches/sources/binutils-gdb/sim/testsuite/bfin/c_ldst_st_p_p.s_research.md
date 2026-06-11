# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_p.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_p.s`
Purpose: minimal regression for plain `[Pn] = Preg/Rreg` stores without auto-update. Important symbols: pointer registers are seeded with `imm32`, stores target only `P4` and `FP`, and readback is via `R5/R6` with `CHECKREG`. Integration role: covers the non-indexed, non-modifying pointer-store form and mixes pointer-register and data-register sources. Risks/study notes: narrow coverage, since only two destinations and three store pairs are exercised; no aliasing or boundary behavior is checked.
