# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dreg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dreg.s`
Purpose: indexed 32-bit load test for `[Pn + imm]`. Important symbols/configuration: `P1/P2/P4/P5/FP` bases, mixed positive/negative offsets, and full-word `CHECKREG` expectations that match the patterned `.dd` data exactly. Integration role: baseline regression for indexed dword loads without extension semantics. Risks/study notes: no `P3`/`SP` coverage here, unlike some sibling tests; correctness assumes offsets are byte displacements into 32-bit data, not word indices.
