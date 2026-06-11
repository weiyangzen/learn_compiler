# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zicfisslp-32.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicfisslp-32.s`
Purpose: positive coverage for `Zicfiss`, compressed variants with `Zcmop`, and `Zicfilp` on RV32. Symbols/config: uses `.option push/pop` and `.option arch, rv32...`; exercises `sspush`, `sspopchk`, `ssrdp`, `ssamoswap.w` with aq/rl/aqrl, compressed `c.sspush/c.sspopchk`, and `lpad`. Dependencies/integration: tests per-block arch switching and multi-extension enablement. Risks/study: strong integration sample because it combines feature gating with opcode families and compressed aliases.
