# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/imm-plus-rreg.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/imm-plus-rreg.s`
Purpose: parser test for address expressions using `%rN` aliases in `imm + reg` forms. Important symbols/config: loads/stores using `%r8` and `%r18` rather than `%g/%o/%l/%i` aliases. Dependencies/integration: register-name parser must accept raw architectural register numbers in memory operands. Risks/study notes: useful dialect/compatibility guard.
