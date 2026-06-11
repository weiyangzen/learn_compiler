# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zfa-zvfh.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfa-zvfh.s`
Purpose: positive testcase for the specific feature intersection “`Zfa` plus (`Zfh` or `Zvfh`)” enabling `fli.h`. Symbols/config: `target`; tests decimal, hex-float, and symbolic `inf`/`nan` half literals. Dependencies/integration: hits extension-combination gating, not just opcode existence. Risks/study: good edge-value sample for literal normalization.
