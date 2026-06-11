# Research: sources/binutils-gdb/gas/testsuite/gas/arm/cde-warnings.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/cde-warnings.s`
Purpose: negative/warning-heavy CDE test. Important symbols/config: many invalid immediates, bad coprocessor nums, out-of-range regs, `r13/r15` misuse, IT-block constrained-unpredictable cases across scalar and vector `cx*/vcx*` families. Dependencies: CDE validator and warning policy. Integration role: strong robustness suite for newly added CDE support. Risks/study: comments classify each failure/warning class.
