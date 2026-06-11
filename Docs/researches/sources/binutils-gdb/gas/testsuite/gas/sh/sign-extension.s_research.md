# Research: sources/binutils-gdb/gas/testsuite/gas/sh/sign-extension.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/sign-extension.s`
Purpose: immediate sign-extension test. Important symbols/config: `mov #0xfffffff0, r0` under `.align 2`. Dependencies/integration: checks that the assembler accepts and truncates/sign-extends a negative immediate into SH `mov #imm8`. Risks/study notes: very focused regression test for constant folding and diagnostic policy.
