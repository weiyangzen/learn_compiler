# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zcmp-mv.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmp-mv.s`
Purpose: positive coverage for `Zcmp` move-family instructions between ABI-saved registers and general regs. Symbols/config: `target`; tests `cm.mva01s` and `cm.mvsa01` with valid-looking and boundary register combinations. Dependencies/integration: depends on register-class validation for compressed move encodings. Risks/study: good for parser acceptance around ABI names versus raw `xN`; compare with push/pop tests for the rest of Zcmp.
