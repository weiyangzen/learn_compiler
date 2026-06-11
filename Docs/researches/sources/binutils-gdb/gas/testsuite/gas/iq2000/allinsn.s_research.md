# Research: sources/binutils-gdb/gas/testsuite/gas/iq2000/allinsn.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/iq2000/allinsn.s`
Purpose: large IQ2000 opcode acceptance corpus spanning ALU, branches, coprocessor moves, yield-like instructions, loads/stores, and architecture-specific primitives. Dependencies/integration: uses one global label per mnemonic family and many `%N` register placeholders to drive operand parsing/encoding. Risks/study notes: a few comments expose assembler quirks, e.g. `luc32` not following `jcr`; otherwise the file is mainly breadth coverage.
