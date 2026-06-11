# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/fpcmpshl-diag.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/fpcmpshl-diag.s`
Purpose: negative tests for FPCMP*SHL instructions. Important symbols/config: bad imm2 value `4` and invalid floating-register class/number selections (`%f33`, `%f53`, etc.). Dependencies/integration: checks both immediate range and even/double-register alignment rules. Risks/study notes: these instructions are register-encoding-sensitive, so bad-register diagnostics matter.
