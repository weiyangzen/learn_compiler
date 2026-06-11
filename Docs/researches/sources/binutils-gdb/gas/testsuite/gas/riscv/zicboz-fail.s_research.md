# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zicboz-fail.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicboz-fail.s`
Purpose: negative coverage for `Zicboz` zero-cache-block addressing rules. Symbols/config: `target`; bare reg, nonzero offsets, and arithmetic expressions that do not fold to zero are rejected. Dependencies/integration: tests syntax plus zero-offset semantic enforcement. Risks/study: highlights that expression folding matters to legality.
