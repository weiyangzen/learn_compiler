# Research: sources/binutils-gdb/gas/testsuite/gas/arm/attr-override-cpu-directive.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-override-cpu-directive.s`
Purpose: explicit attribute override test. Important symbols/config: `.cpu arm7tdmi` but custom `Tag_CPU_name`, `Tag_CPU_arch`, `Tag_ARM_ISA_use`, `Tag_THUMB_ISA_use`. Dependencies: precedence of explicit attributes over inferred `.cpu` defaults. Integration role: verifies manual attributes can replace auto-generated values. Risks/study: metadata-only.
