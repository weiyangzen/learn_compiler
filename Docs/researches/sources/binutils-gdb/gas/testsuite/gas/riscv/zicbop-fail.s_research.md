# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zicbop-fail.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicbop-fail.s`
Purpose: negative testcase for `Zicbop` prefetch immediate bounds. Symbols/config: `target`; `prefetch.i/r/w` use out-of-range positive/negative offsets. Dependencies/integration: assembler must enforce the immediate window for prefetch instructions. Risks/study: compact boundary file; no operand-class noise.
