# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zihintntl.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zihintntl.s`
Purpose: positive alias/macrology test for `Zihintntl` and compressed hint forms. Symbols/config: defines `INSN_SEQ` and `INSN_SEQ_C` macros, uses `.option arch, +zcb` to trigger compression and explicit `c.ntl.*` names. Dependencies/integration: checks macro expansion, alias recognition, and auto-compression interplay. Risks/study: comments explain the intended compression path, making this a good study file for hint alias behavior.
