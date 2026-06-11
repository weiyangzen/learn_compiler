# Research: sources/binutils-gdb/gas/testsuite/gas/sh/reg-prefix.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/reg-prefix.s`
Purpose: parser test for a prefixed register token. Important symbols/config: single instruction `mov.l @r1,$r0`. Dependencies/integration: exercises whether `$r0` is accepted or normalized by the SH frontend. Risks/study notes: tiny but syntax-sensitive; likely guards compatibility with alternate assembler dialects.
