# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/save-args.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/save-args.s`
Purpose: syntax test for `save` argument variants. Important symbols/config: bare `save`, canonical `save %sp, -96, %sp`, and reordered alias `save -96, %sp, %sp`. Dependencies/integration: synthetic-instruction normalization. Risks/study notes: catches alias parsing regressions.
