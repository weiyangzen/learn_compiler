# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-a.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-a.s`
Purpose: exhaustive IA-64 arithmetic/logic/compare opcode acceptance fixture, centered on `_start` and covering predication, immediates, packed ops, `cmp*`/`cmp4*`, and slot-syntax variants. Dependencies/integration: drives GAS IA-64 opcode parsing/encoding for integer and multimedia-style instructions; it is self-contained but depends on assembler knowledge of predicate registers, bundled syntax, and immediate range rules. Risks/study notes: broad coverage but no expected-output annotations here, so semantic intent is “assemble successfully”; the many near-boundary immediates (`-0x2000`, `0x1FFF`, compare immediate `3`, etc.) are the high-value spots for operand-class and alias resolution.
