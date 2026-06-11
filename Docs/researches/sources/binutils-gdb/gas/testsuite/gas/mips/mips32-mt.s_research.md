# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips32-mt.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32-mt.s`
Very broad MIPS MT ASE corpus for MIPS32, covering `dmt/dvpe/emt/evpe`, `fork/yield`, massive `mftc0/mttc0` selector coverage, GPR/HI/LO/DSP/FPU/CP2 moves, `mftr/mttr`, and `pause`. Its role is comprehensive opcode/selector acceptance testing for the MT backend; the obvious risk is selector-field range or aliasing bugs.
