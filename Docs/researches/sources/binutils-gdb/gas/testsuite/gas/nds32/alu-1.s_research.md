# Research: sources/binutils-gdb/gas/testsuite/gas/nds32/alu-1.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/nds32/alu-1.s`
Purpose: positive ALU/core instruction coverage for NDS32. Symbols/config: `foo` label with arithmetic, logic, rotates, sign/zero-extend, divide, and combined shift-op instructions. Integration role: verifies opcode table and operand formats across common three-register and immediate variants. Risks/study: watch mixed 2-operand, 3-operand, and 4-operand forms like `divr` and `*_slli`.
