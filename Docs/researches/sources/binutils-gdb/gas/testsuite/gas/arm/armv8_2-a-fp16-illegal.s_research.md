# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_2-a-fp16-illegal.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_2-a-fp16-illegal.s`
Purpose: negative FP16 fused-mac lane addressing test. Important symbols/config: illegal scalar base regs (`s16`, `d8`) and out-of-range lane indices for `vfmal/vfmsl`. Dependencies: Armv8.2-A FP16 lane-selection validator. Integration role: ensures strict lane/base register bounds. Risks/study: very focused.
