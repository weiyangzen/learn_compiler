# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/mism-1.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/mism-1.s`
Purpose: negative architecture-mismatch test starting from `-Av6`. Important symbols/config: expects mismatch errors for sparclite (`divscc`, `scan`), v9 (`movrz`), v9a (`shutdown`), v9b (`edge8n`), and v9e (`aes_kexpand0`). Dependencies/integration: ISA-version checking rather than opcode parsing alone. Risks/study notes: messages allow either generic mismatch text or architecture name.
