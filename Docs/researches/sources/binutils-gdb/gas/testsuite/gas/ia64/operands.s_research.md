# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/operands.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/operands.s`
Purpose: negative/diagnostic-oriented operand-shape test using obviously malformed forms like `zxt1 r1, r2 = r3`. Dependencies/integration: targets operand-count/class checking for integer extension opcodes. Risks/study notes: every line appears intentionally wrong in a different way, so this file is mainly about precise diagnostics rather than assembly success.
