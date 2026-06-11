# Research: sources/binutils-gdb/gas/testsuite/gas/iq2000/yield1.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/iq2000/yield1.s`
Purpose: warning test for a yield instruction (`sleep`) in the delay slot of `jalr`. Dependencies/integration: complements `yield0.s` by using a different branch/jump form. Risks/study notes: helps verify delay-slot hazard checks are not branch-mnemonic-specific.
