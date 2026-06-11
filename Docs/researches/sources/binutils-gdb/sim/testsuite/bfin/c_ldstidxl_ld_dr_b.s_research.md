# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dr_b.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dr_b.s`
Purpose: indexed byte-load test for `B [Pn + imm] (Z)` into data registers. Important symbols/configuration: five base pointers (`P1/P2/P4/P5/FP`), mixed positive and negative byte displacements, zero-extension mode `(Z)`, and large patterned `.data` regions to make specific bytes unique. Integration role: simulator regression for byte indexed addressing and zero-extension behavior. Risks/study notes: offsets are in bytes, so interpretation bugs show up as wrong lane selection; repeated data patterns mean some addresses are not globally unique, so only the checked offsets are authoritative.
