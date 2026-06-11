# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv7-a+virt.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv7-a+virt.s`
Purpose: virtualization extension coverage. Important symbols/config: `hvc`, `eret`, and extensive `mrs/msr` banked register names (`R8_usr`, `SP_hyp`, `ELR_hyp`, etc.) in ARM and Thumb. Dependencies: banked-register namespace tables and virtualization opcode support. Integration role: ABI/tooling-relevant because these names map to special encodings. Risks/study: long inventory but mostly namespace coverage.
