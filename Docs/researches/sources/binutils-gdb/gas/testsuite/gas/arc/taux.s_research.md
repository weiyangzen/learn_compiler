# Research: sources/binutils-gdb/gas/testsuite/gas/arc/taux.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/taux.s`
Purpose: extensive AUX register name coverage. Important symbols/config: many `lr r5,[name]` forms spanning core, cache, DSP, MPU, FP, timers, build config, etc. Dependencies: built-in AUX register name table. Integration role: ensures symbolic AUX names assemble to the right register numbers and remain recognized. Risks/study: mostly naming inventory; duplicates show alias support (`aux_dpfp1l`/`d1l`, etc.).
