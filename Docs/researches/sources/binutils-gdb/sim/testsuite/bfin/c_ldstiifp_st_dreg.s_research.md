# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstiifp_st_dreg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstiifp_st_dreg.s`
Purpose: frame-pointer-relative stores of full data registers to negative offsets. Important symbols/configuration: `FP` is anchored at `DATA_ADDR_1 + 0xC8`, stores fill descending slots from `-4` to `-128`, and readback uses the same offsets immediately. Integration role: regression for stack-frame-style stores where the displacement is negative from `FP`. Risks/study notes: only negative displacements are covered; like other same-mode readback tests, mirrored address bugs could hide.
