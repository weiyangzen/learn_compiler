# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/operand-or.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/operand-or.s`
Purpose: tests `fclass` operand parsing when multiple symbolic class bits are ORed together with `|`. Dependencies/integration: GAS must fold symbolic FP-class constants into a single mask expression. Risks/study notes: this is a parser-expression test, not an opcode test; precedence and symbol-to-mask mapping are the sensitive parts.
