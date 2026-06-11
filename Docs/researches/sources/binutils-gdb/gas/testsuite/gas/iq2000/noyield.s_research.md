# Research: sources/binutils-gdb/gas/testsuite/gas/iq2000/noyield.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/iq2000/noyield.s`
Purpose: ensures yield-like instructions such as `sleep` do not trigger warnings when not placed in branch delay slots. Dependencies/integration: negative-control companion to `yield*` warning tests. Risks/study notes: simple structure makes mismatched warning behavior easy to pinpoint.
