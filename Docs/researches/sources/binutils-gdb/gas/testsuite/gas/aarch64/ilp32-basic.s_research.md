# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/ilp32-basic.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ilp32-basic.s`
Small positive ILP32 relocation/ABI test for `adrp`, `:lo12:`, GOT forms, and 32-bit value movement via `mov w0, w4`. It depends on ILP32 AArch64 relocation handling and is a good study note for how GAS should mix 64-bit address materialization with 32-bit data operations.
