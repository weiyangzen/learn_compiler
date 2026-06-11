# Research: sources/binutils-gdb/gas/testsuite/gas/iq2000/hazard0.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/iq2000/hazard0.s`
Purpose: hazard-warning regression where a loaded register `%10` is immediately reused in the next instruction. Dependencies/integration: comments explicitly state GAS should warn about load hazards. Risks/study notes: minimal, focused, and good for matching exact hazard-detection rules.
