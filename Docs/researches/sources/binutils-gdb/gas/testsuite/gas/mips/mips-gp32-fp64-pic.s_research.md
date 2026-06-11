# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp64-pic.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp64-pic.s`
Purpose: PIC macro test under `gp32/fp64`, where the main visible difference is 64-bit FPU constant loading (`li.d $f0`) and the intentional `add.d` line that should warn under `-mfp32` assumptions. Risk is FPR-width-sensitive expansion, especially constant materialization via GOT vs immediate synthesis.
