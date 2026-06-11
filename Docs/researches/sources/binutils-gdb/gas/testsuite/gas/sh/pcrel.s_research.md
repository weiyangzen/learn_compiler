# Research: sources/binutils-gdb/gas/testsuite/gas/sh/pcrel.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/pcrel.s`
Purpose: ELF-style SH PC-relative addressing test similar to `pcrel-coff.s`. Important symbols/config: `@(litpool,pc)`, `@(litpool+4,pc)`, raw numeric displacement, `mova @(litpool-.,pc), r0`, and literal `code - .`. Dependencies/integration: covers symbolic displacement parsing and relocation/fixup generation for SH PC-relative loads. Risks/study notes: useful for comparing symbolic versus already-folded numeric forms.
