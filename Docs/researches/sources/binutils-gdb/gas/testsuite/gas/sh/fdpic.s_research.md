# Research: sources/binutils-gdb/gas/testsuite/gas/sh/fdpic.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/fdpic.s`
Purpose: relocation smoke test for SH FDPIC relocation suffixes. Important symbols/config: emits `.long` entries using `@PCREL`, `@FUNCDESC`, `@GOT`, `@GOTOFF`, `@GOTFUNCDESC`, and `@GOTOFFFUNCDESC` on symbol `foo`. Dependencies/integration: assembler must parse and emit the correct relocation kinds for FDPIC-enabled targets. Risks/study notes: ABI-facing; failures usually indicate relocation mapping regressions.
