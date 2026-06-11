# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_2-a-fp16.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_2-a-fp16.s`
Purpose: positive Armv8.2-A FP16 fused multiply-add long coverage. Important symbols/config: macros generate `vfmal.f16`/`vfmsl.f16` on d/q forms with scalar lanes. Dependencies: FP16 vector-lane encodings. Integration role: acceptance corpus for these newer FP16 long forms. Risks/study: macros intentionally vary low/high register numbers and lane selections.
