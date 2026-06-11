# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zdinx.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zdinx.s`
Purpose: positive coverage for `Zdinx`, where FP double operations are encoded with integer register operands. Symbols/config: `target`; includes arithmetic, fused ops, conversions, sign-injection, compares, moves, and classification, often with and without explicit rounding modes. Dependencies/integration: depends on parser accepting integer regs in FP opcode positions and enforcing legal optional rounding syntax. Risks/study: strong opcode breadth; watch especially `fgt`/`fge` aliases and integer-register naming in disassembly.
