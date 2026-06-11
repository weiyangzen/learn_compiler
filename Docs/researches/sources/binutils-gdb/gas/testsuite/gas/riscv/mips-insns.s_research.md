# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/mips-insns.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mips-insns.s`
Purpose: positive coverage for vendor `xmips*` extension mnemonics under scoped `.option arch` pushes. It checks subextensions `xmipscbop`, `xmipscmov`, `xmipsexectl`, and `xmipslsp` with representative operand ranges. Integration role is vendor-extension parsing and isolation; risk is bleeding vendor mnemonics into the base ISA or mishandling extension scoping.
