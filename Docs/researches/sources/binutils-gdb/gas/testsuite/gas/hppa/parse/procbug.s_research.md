# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/procbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/procbug.s`
- Purpose: Regression around `.proc`/`.entry`/`.exit` directive combinations.
- Important symbols/configuration: `divu` has `.proc` + `.callinfo` but no `.entry`; `divu2` adds `.entry` and `.exit`.
- Dependencies/integration: Tests procedure-state tracking in GAS.
- Risks/study notes: Good minimal case for assembler procedure lifecycle validation.
