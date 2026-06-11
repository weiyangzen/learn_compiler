# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/v9branch1.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v9branch1.s`
Purpose: acceptance test for maximum legal v9 branch distances. Important symbols/config: `brz,pt` and `bne,pt` with `.skip` padding up to limit-minus-padding in both forward and backward directions. Dependencies/integration: relocation range calculation for v9 branch encodings. Risks/study notes: boundary math is deliberate; off-by-one bugs show up here.
