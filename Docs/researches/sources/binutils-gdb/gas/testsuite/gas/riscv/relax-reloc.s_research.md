# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/relax-reloc.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/relax-reloc.s`
Purpose: same relocation forms as `no-relax-reloc.s` but in the default relaxable mode. Integration role is ensuring relaxable sequences still get correct relocation annotations before the linker potentially rewrites them. Risk is missing `R_RISCV_RELAX`-adjacent behavior or incorrect pairing with AUIPC anchors.
