# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zcmop.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmop.s`
Purpose: positive mnemonic-acceptance test for compressed MOP instructions. Symbols/config: `target`; enumerates odd-numbered `c.mop.N` forms from 1 to 15. Dependencies/integration: hits opcode-table entries for `Zcmop`. Risks/study: only mnemonic coverage; missing invalid-number cases and operand semantics because these forms are operandless.
