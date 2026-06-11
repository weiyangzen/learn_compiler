# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zhinx.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zhinx.s`
Purpose: broad positive coverage for `Zhinx` half-precision integer-register FP syntax, including conversions to/from wider FP formats. Symbols/config: `target`; arithmetic, fused ops, integer conversions, `fcvt.{s,d,q}.h`, reverse conversions, comparisons, and aliases. Dependencies/integration: requires half-precision, integer-register FP operand handling, and conversion opcode gating. Risks/study: good extension-crossing sample because it mixes H with S/D/Q conversions.
