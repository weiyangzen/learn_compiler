# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zilsd-zclsd-fail.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zilsd-zclsd-fail.s`
Purpose: negative coverage for `Zilsd/Zclsd` load/store-double legality. Symbols/config: `target`; includes base `ld/sd` and compressed `c.ld/c.sd/c.ldsp/c.sdsp` forms chosen to violate register/offset constraints. Dependencies/integration: tests both extension gating and operand restrictions, especially stack-pointer compressed forms. Risks/study: useful for understanding which registers/immediates are invalid, since the positives are nearby.
