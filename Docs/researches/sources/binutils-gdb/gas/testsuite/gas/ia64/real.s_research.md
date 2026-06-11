# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/real.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/real.s`
Purpose: tests `real10(.ua)` and `real16(.ua)` emission in `.lsb` data context with surrounding `data1` sentinels. Dependencies/integration: validates FP literal encoding, alignment/unaligned variants, and little-endian layout. Risks/study notes: useful for binary-output verification; the sentinels likely help detect size/alignment mistakes.
