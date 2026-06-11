# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/ldmf-stmf.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldmf-stmf.s`
Purpose: positive coverage for `ldmfs/ldmfd` and store counterparts with and without ASI. Important symbols/config: scalar `%f1` and double `%f32` forms across several addressing styles. Dependencies/integration: FP register-class enforcement plus memory-stream opcode parsing. Risks/study notes: `%f32` indicates double-register alignment expectations.
