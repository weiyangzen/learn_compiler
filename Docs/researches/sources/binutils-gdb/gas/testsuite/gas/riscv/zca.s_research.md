# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zca.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zca.s`
Purpose: broad positive coverage for `Zca` compressed integer instructions and near-equivalent base forms. Symbols/config: `target` plus many compressed ops (`c.li`, `c.lw`, `c.ldsp`, `c.addi16sp`, branches/jumps, `c.ebreak`), including explicit immediates and stack-pointer forms. Dependencies/integration: relies on assembler compression rules, register-class restrictions, and branch-to-label resolution. Risks/study: good breadth, but no explicit `.option arch`; study alongside fail tests to see which constraints are enforced here versus rejected elsewhere.
