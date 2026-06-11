# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-sme2-1.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-sme2-1.s`
Purpose: positive SME2.1 syntax test. It accepts `pfalse pn*.b`, `mov pnX.b, pnY.b`, and `ldr/str pnN, [...]` with legal base registers and `mul vl` offsets in range `[-256, 255]`. Study note: this file establishes the valid subset that the preceding invalid file negates, especially for bare `pn` memory syntax without explicit `.b` on loads/stores.
