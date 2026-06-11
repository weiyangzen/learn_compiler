# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zcb.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcb.s`
Purpose: positive testcase for `Zcb` byte/halfword compressed memory ops and compressed integer transforms. Symbols/config: `target`; compares normal ops (`lbu`, `lh`, `sb`, `zext.b`, `mul`) with compressed forms (`c.lbu`, `c.zext.*`, `c.not`, `c.mul`). Dependencies/integration: depends on Zcb-specific parser/encoder support and alias handling for sign/zero-extension pseudos. Risks/study: useful for opcode presence, but it does not probe illegal register/immediate combinations.
