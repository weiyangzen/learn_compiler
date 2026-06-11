# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/a-ext-64.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/a-ext-64.s`
Purpose: exhaustive RISC-V A-extension positive coverage for RV64 including word and doubleword atomics. Symbols/config: `lr/sc/amo*` with both `0(a0)` and `(a0)` forms, and `.aq/.rl/.aqrl` suffixes. Integration role: validates operand syntax and fence-bit suffix parsing across all atomic ops. Risks/study: compare with 32-bit `a-ext.s` to isolate RV64-only `*.d` forms.
