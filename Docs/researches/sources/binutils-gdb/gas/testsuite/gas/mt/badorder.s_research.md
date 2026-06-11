# Research: sources/binutils-gdb/gas/testsuite/gas/mt/badorder.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/badorder.s`
Purpose: rejects otherwise-valid operands in the wrong order. Symbols/config: malformed `addui R1, #32 R2` missing comma/order mismatch. Integration role: syntax/grammar validation rather than opcode semantics. Risks/study: may trigger either tokenization or operand-class error depending on parser.
