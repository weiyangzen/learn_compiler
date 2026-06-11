# Research: sources/binutils-gdb/gas/testsuite/gas/or1k/allinsn.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/or1k/allinsn.s`
Purpose: massive positive opcode/reloc/range coverage for OpenRISC 1000. Symbols/config: local/global data/text labels plus near-exhaustive instruction forms, boundary immediates, reloc functions `lo/hi/ha`, `adrp`, MAC ops, and branches. Integration role: central oracle for opcode parser, operand bounds, alias handling, reloc syntax, and sign/unsigned immediate acceptance. Risks/study: this is the best single map of OR1K GAS syntax visible in the prompt.
