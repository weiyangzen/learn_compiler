# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/entrybug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/entrybug.s`
- Purpose: Regression around `.ENTRY` with explicit entry-register metadata.
- Important symbols/configuration: `.PARAM foo,RTNVAL=GR`; `.CALLINFO FRAME=128,NO_CALLS,ENTRY_GR=1,ENTRY_FR=11`.
- Dependencies/integration: Tests procedure-header bookkeeping for entry GR/FR counts.
- Risks/study notes: Small but important for assembler-side ABI annotation parsing.
