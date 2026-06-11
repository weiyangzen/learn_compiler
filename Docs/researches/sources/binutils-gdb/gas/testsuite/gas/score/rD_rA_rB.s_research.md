# Research: sources/binutils-gdb/gas/testsuite/gas/score/rD_rA_rB.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/score/rD_rA_rB.s`
Purpose: S+core relaxation coverage for three-register arithmetic/logical/shift ops collapsing to compressed two-operand forms. Symbols/config: extensive macro-based test over `addc.c`, `sub.c`, `and.c`, `or.c`, `xor.c`, `sra.c`, `srl.c`, `sll.c`. Dependencies/integration: assembler must detect `rD==rA` patterns and low-register eligibility. Risks/study: high-value rule-encoding test.
