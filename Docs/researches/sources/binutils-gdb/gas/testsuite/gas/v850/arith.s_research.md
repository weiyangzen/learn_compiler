# Research: sources/binutils-gdb/gas/testsuite/gas/v850/arith.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/v850/arith.s`
Purpose: positive GAS opcode coverage for V850 arithmetic/shift/saturating instructions. Important symbols: global entry `arith_opcodes`; exercises register, immediate, and 3-operand forms like `addi`, `mulhi`, `satsubi`, `sar/shl/shr` with edge immediates such as `31`. Dependencies/integration: consumed by the V850 GAS testsuite to validate parser and encoder coverage. Risks/study: no expected diagnostics or disassembly checks are embedded here, so it mainly guards acceptance/encoding breadth, not semantic correctness.
