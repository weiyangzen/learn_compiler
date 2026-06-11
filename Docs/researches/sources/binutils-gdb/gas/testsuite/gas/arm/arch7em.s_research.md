# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arch7em.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch7em.s`
Purpose: ARMv7E-M DSP/media/saturation coverage. Important symbols/config: `pkh*`, packed add/sub families, multiply-accumulate families, `ssat16/usat16`, byte/halfword extend ops. Dependencies: v7E-M DSP extension and register constraint handling. Integration role: comprehensive positive corpus for v7E-M scalar DSP instructions. Risks/study: many families reuse operand validators; file is broad rather than deep per instruction.
