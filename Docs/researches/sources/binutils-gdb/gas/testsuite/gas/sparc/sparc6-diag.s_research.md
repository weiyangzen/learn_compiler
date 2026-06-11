# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/sparc6-diag.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/sparc6-diag.s`
Purpose: negative diagnostics for SPARC6 instructions. Important symbols/config: bad `dictunpack` immediate, invalid non-double FP regs in `dictunpack` and `fps*64x` ops. Dependencies/integration: immediate range and double-register alignment checks. Risks/study notes: tightly scoped operand-validator coverage.
