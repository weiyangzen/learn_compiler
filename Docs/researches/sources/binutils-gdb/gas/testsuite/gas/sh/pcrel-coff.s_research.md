# Research: sources/binutils-gdb/gas/testsuite/gas/sh/pcrel-coff.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/pcrel-coff.s`
Purpose: tests SH PC-relative literal-pool addressing in a COFF-flavored style. Important symbols/config: label `code`, literal label `litpool`, `mov.l` with symbolic and numeric PC-relative forms, `mova`, and data expression `code - .`. Dependencies/integration: assembler must compute PC-relative offsets correctly across instruction and data boundaries. Risks/study notes: literal-pool arithmetic and `.`-relative expressions are classic backend-specific pitfalls.
