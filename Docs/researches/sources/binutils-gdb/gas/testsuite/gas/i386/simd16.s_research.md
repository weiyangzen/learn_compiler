# Research: sources/binutils-gdb/gas/testsuite/gas/i386/simd16.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/simd16.s`
Simple wrapper that switches to `.code16` and includes `simd.s`; dependency is entirely the shared corpus; role is re-running the SIMD matrix in 16-bit mode; risk is inherited assumptions from the included file under a different address-size default.
