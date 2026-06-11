# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_st_dreg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_st_dreg.s`
Purpose: indexed 32-bit store regression for full data registers. Important symbols/configuration: large positive/negative displacements, `.space (0x2000)` padding, and immediate readback from the exact same indexed locations. Integration role: core simulator test for full-width indexed store encoding and effective-address computation. Risks/study notes: because readback uses the same addressing mode family, a symmetric encoder/decoder bug could potentially mask itself if both store and load are broken the same way.
