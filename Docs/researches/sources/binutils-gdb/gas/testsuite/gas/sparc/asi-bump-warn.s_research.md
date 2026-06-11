# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/asi-bump-warn.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/asi-bump-warn.s`
Purpose: warning-path test that an ASI load bumps required hardware capability. Important symbols/config: `lda [%g0] #ASI_P, %g1`. Dependencies/integration: assembler must associate opcode/ASI use with architecture capability diagnostics. Risks/study notes: this is about metadata/warnings, not encoding failure.
