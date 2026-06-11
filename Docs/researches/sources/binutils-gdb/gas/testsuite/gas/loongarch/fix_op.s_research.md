# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/fix_op.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/fix_op.s`
Purpose: coverage of fixed-format integer/bit-manipulation LoongArch ops. Important symbols/config: count/bit-reverse ops, shifts/rotates, arithmetic/logical ops, mul/div, CRC, `break`/`dbcl`, and immediate boundary checks for `alsl`, `bytepick`, `bstr*`, and LA32R aliases. Dependencies/integration: stresses opcode tables plus immediate-range validation on non-memory integer instructions. Risks/study notes: boundary immediates are the key, especially `bstr*` endpoints and shift widths.
