# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-spec-reg.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-spec-reg.s`
Purpose: special-register transfer coverage for Armv8.1-M FP/security regs. Important symbols/config: `vmrs/vmsr` with `FPSCR`, `FPSCR_nzcvqc`, `VPR`, `P0`, `FPCXT_NS`, `FPCXT_S`. Dependencies: VFP/system register name parsing. Integration role: complements vldr/vstr-based special-register tests. Risks/study: mostly namespace validation.
