# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/outofrange.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/outofrange.s`
Purpose: branch-range diagnostic test. Important symbols/config: `bl.s`, `bnc.s`, `bra.s` to distant `label`, padded by many `ld24` instructions, with expected dg-errors. Dependencies/integration: validates short-branch range checking after layout. Risks/study notes: the repetition is intentional to push the target out of range.
