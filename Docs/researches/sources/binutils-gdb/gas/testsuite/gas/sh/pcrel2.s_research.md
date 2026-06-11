# Research: sources/binutils-gdb/gas/testsuite/gas/sh/pcrel2.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/pcrel2.s`
Purpose: mixed branch and data-expression PC-relative test. Important symbols/config: `bf foo`, `bra foo`, data label `bar` with `.long/.word/.byte . - foo`. Dependencies/integration: combines branch fixups with absolute data expressions to verify section-relative arithmetic and size truncation handling. Risks/study notes: `.byte . - foo` is especially useful for overflow/sign-extension regressions.
