# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/exitbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/exitbug.s`
- Purpose: Procedure termination regression.
- Important symbols/configuration: Exports `foo`, opens `.PROC`, emits `.CALLINFO FRAME=0`, then ends immediately with `.PROCEND`.
- Dependencies/integration: Tests whether a procedure can legally omit `.ENTRY`/`.EXIT`.
- Risks/study notes: Useful for state-machine edge cases in procedure handling.
