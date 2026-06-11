# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zqinx.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zqinx.s`
Purpose: broad positive coverage for `Zqinx`, quad-precision integer-register FP syntax. Symbols/config: `target`; arithmetic, fused ops, integer conversions, cross-format conversions, sign ops, compares, and aliases. Dependencies/integration: requires Q-format support plus integer-register FP operand handling. Risks/study: good parity check against `zfinx`/`zdinx`/`zhinx`; especially useful for operand-class consistency across precisions.
