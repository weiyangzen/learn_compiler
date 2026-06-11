# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/b-ext-64.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/b-ext-64.s`
Purpose: positive coverage for RV64 bit-manip extension including word/uw and immediate-bit forms. Symbols/config: `clz/ctz/cpop`, min/max, rotates, carryless multiply, `*.uw`, `bclri/bseti/binvi/bexti` up to bit 63, plus register aliases for immediate forms. Integration role: validates full B-extension parser across RV64-only instructions and aliases. Risks/study: compare with `b-ext.s` to separate RV64 additions.
