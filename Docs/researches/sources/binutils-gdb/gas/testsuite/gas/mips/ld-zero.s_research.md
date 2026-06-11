# Research: sources/binutils-gdb/gas/testsuite/gas/mips/ld-zero.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/ld-zero.s`
Purpose: regression input for MIPS load-to-`$0` encodings, specifically `lb/lbu/lh/lhu/lw` with a large absolute displacement from `$2`. Important detail is the forced aligned zero padding (`.align 4,0` and `.space 16`), which supports disassembly-based checks; risk is mostly around special-casing writes to register zero or formatting oddities in `objdump`.
