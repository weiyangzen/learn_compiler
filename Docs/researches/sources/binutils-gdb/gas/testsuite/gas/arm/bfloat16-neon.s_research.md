# Research: sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16-neon.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16-neon.s`
Purpose: positive BF16 Neon instruction coverage. Important symbols/config: `vdot.bf16`, lane forms, `vmmla.bf16`, `vfmat/vfmab.bf16`, `vcvt.bf16.f32`, and conditional Thumb-only `vcvtne` under `COMPILING_FOR_THUMB`. Dependencies: BF16 Neon encoders and conditional restrictions by state. Integration role: main acceptance corpus for BF16 vector ops. Risks/study: comments explain why specific register numbers were chosen for encoding coverage.
