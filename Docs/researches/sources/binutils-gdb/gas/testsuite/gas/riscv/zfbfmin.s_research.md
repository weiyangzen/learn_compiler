# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zfbfmin.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfbfmin.s`
Purpose: positive coverage for BF16 minimum conversion extension syntax. Symbols/config: `target`; tests `fcvt.bf16.s` with/without rounding mode and `fcvt.s.bf16`. Dependencies/integration: relies on BF16 opcode support and rounding-mode acceptance only where legal. Risks/study: minimal but enough to distinguish bidirectional conversion support.
