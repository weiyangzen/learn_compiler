# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-swap-2.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-swap-2.s`
- Purpose: large source-swapping test for AVX/AVX2 three-operand arithmetic, logic, integer SIMD, and compare instructions on XMM/YMM registers.
- Dependencies/integration: targets opcode-table entries where operand ordering or internal source-slot mapping matters; risk is positive-only coverage, but the wide mnemonic set makes it valuable for accidental operand-order regressions.
