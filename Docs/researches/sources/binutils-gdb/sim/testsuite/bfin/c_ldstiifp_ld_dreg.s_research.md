# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstiifp_ld_dreg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstiifp_ld_dreg.s`
Purpose: frame-pointer-relative 32-bit load regression using both positive and negative offsets from `FP`. Important symbols/configuration: `FP` is set to `DATA_ADDR_1 + 0xc8`, then the test walks outward in both directions with loads like `[FP + -128]` and `[FP + 128]`; the huge contiguous `.data` block is deliberately large enough to make this safe. Integration role: verifies the FP-relative immediate addressing form independently from generic `Pn + const`. Risks/study notes: because all accesses are via `FP`, this file is particularly useful for catching dedicated frame-pointer decode issues or sign handling mistakes on negative displacements.
