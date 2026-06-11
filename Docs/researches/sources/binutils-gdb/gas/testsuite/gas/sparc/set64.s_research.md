# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/set64.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/set64.s`
Purpose: broad test of sparc64 synthetic constant materialization (`set`, `setuw`, `setsw`, `setx`). Important symbols/config: many boundary constants, symbol operands, and comments about unsupported large base-10 literals. Dependencies/integration: synthetic instruction expander, sign/zero-extension policy, and relocation choice for 64-bit constants. Risks/study notes: very valuable for immediate splitting edge cases.
