# Research: sources/binutils-gdb/gas/testsuite/gas/arm/bundle.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/bundle.s`
Purpose: bundle-alignment behavior without explicit lock, including relaxed branches. Important symbols/config: `.bundle_align_mode 4`, macros emit ARM/Thumb instructions and branch variants at many offsets, with a far target. Dependencies: bundling, padding, and Thumb branch relaxation. Integration role: ensures emitted instructions respect bundle boundaries after relaxation. Risks/study: far-target padding intentionally forces long-branch decisions.
