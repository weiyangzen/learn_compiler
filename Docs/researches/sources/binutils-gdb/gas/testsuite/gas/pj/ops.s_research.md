# Research: sources/binutils-gdb/gas/testsuite/gas/pj/ops.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pj/ops.s`
Purpose: exhaustive opcode acceptance test for the `pj` target, spanning JVM-like bytecodes and many architecture-specific ops. Symbols/config: many `.L*` labels for branch targets, dense linear opcode list, `tableswitch` and `lookupswitch` payloads with `.align` and relative offsets. Integration role: validates mnemonic table, operand parsing, branch relocation, switch-table layout, and architecture extensions in one corpus. Risks/study: read in two halves: standard JVM bytecodes first, then target-specific privileged/cache/global-register ops.
