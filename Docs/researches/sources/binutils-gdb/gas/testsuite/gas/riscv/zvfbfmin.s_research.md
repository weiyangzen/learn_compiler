# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zvfbfmin.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvfbfmin.s`
Purpose: positive coverage for vector BF16 narrowing/widening conversion instructions. Symbols/config: `target`; `vfncvtbf16.f.f.w` and `vfwcvtbf16.f.f.v`, both masked and unmasked. Dependencies/integration: depends on vector BF16 extension enablement and mask syntax. Risks/study: small but checks both conversion directions.
