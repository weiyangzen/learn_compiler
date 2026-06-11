# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zvkb.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvkb.s`
Purpose: positive vector crypto-bitmanip coverage for `Zvkb`. Symbols/config: subset of vector bit operations: `vandn`, `vbrev8`, `vrev8`, rotates, immediate rotates. Dependencies/integration: overlaps `Zvbb` but likely scoped to the crypto subset. Risks/study: useful for extension-subset gating rather than new syntax.
