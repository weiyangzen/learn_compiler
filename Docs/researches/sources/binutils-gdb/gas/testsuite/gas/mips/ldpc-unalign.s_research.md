# Research: sources/binutils-gdb/gas/testsuite/gas/mips/ldpc-unalign.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldpc-unalign.s`
Purpose: tests `ldpc` against aligned and unaligned PC-relative targets (`1f+4`, `2f`, `2f+4`) before and after an `.align 3`. Important study point is that the labels are deliberately arranged so some references cross alignment boundaries; risk is incorrect alignment diagnostics or wrong PC-relative fixup rounding.
