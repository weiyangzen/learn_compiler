# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_st_dr_b.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_st_dr_b.s`
Purpose: indexed byte-store regression with large positive and negative displacements. Important symbols/configuration: `.space (0x2000)` before and after data creates safe scratch distance for offsets like `0x1101` and `-0x1049`; readback uses `B [...] (Z)` so only the stored low byte is validated. Integration role: stress-tests effective-address calculation for byte stores far from the symbolic base. Risks/study notes: only the low 8 bits of each source register matter, so upper-bit corruption would be invisible; this file is more about address math than full-register storage.
