# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar+fp.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar+fp.s`
Purpose: ARMv8-R/A FP extension coverage in ARM and Thumb. Important symbols/config: `vsel*`, `vmaxnm/vminnm`, `vcvt*`, `vrint*`, FP16 convert ops, and `vmrs/vmsr MVFR2`. Dependencies: FP ARMv8 extension and new system register names. Integration role: acceptance corpus for ARMv8-R/A FP features. Risks/study: ARM block uses `vrintreq`; Thumb uses `vrintr`, so state-specific accepted mnemonics matter.
