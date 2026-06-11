# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_st_dreg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_st_dreg.s`
Purpose: immediate-offset 32-bit store regression. Important symbols: full-word stores to `P1`, `P2`, optionally `P3`/`SP` under `.ifndef BFIN_HOST`, and `FP`; immediate readback uses the same direct offsets. Integration role: direct-address analogue of the indexed dword-store tests. Risks/study notes: environment-dependent compilation means host runs do not exercise all base registers; symmetric store/load bugs remain a general masking risk.
