# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/dcti-couples.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/dcti-couples.s`
Purpose: architecture-policy test around paired delayed-control-transfer instructions. Important symbols/config: back-to-back `bcc`/`b` and later `b`/`b`, with comments about unpredictability or deprecation on certain architectures. Dependencies/integration: assembler warning/acceptance policy for DCTI couples across SPARC levels. Risks/study notes: semantic comments are the test’s meaning; behavior is version-sensitive.
