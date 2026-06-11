# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/ext.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/ext.s`
Purpose: tests zero/sign-extension pseudo-instructions across normal and compressed-enabled modes, with RV64-only `zext.w/sext.w` gated by `__64_bit__`. Important config is `.option norvc` followed by `.option arch, +c`, so the same mnemonics are checked under different compression availability. Integration role is pseudo expansion and extension selection; risk is mode-dependent rewrites or wrong RV32/RV64 gating.
