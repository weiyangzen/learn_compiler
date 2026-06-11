# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/mwait.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/mwait.s`
Purpose: tests `%mwait` register writes plus `mwait` instruction forms. Important symbols/config: `wr ... %mwait`, `mwait %g1`, `mwait 0x3`. Dependencies/integration: special register plus standalone opcode parsing. Risks/study notes: immediate/register overloads are both covered.
