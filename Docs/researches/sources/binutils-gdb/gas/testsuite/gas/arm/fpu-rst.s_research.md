# Research: sources/binutils-gdb/gas/testsuite/gas/arm/fpu-rst.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/fpu-rst.s`
Purpose: architecture/FPU state reset semantics test. Important symbols/config: `.arch armv8-a`, `.arch_extension fp`, `.fpu vfpv2/fp-armv8`, repeated `vfms.f32` comments marking OK/ERROR expectations. Dependencies: feature-reset logic when `.arch` or `.fpu` directives change. Integration role: catches stale-feature bugs in assembler state. Risks/study: comments are the expected behavior.
