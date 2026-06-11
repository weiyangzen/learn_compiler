# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_st_dr_h.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_st_dr_h.s`
Purpose: indexed halfword-store regression with large displacements. Important symbols: same scratch-space strategy as the byte-store test, `W [base + imm] = Rn`, and zero-extended `W [...] (Z)` readback that checks the stored low 16 bits only. Integration role: validates halfword store address generation and lane placement under long displacements. Risks/study notes: halfword alignment and byte ordering are central here; no sign-extending readback is used, so the test does not differentiate data interpretation beyond raw stored bits.
