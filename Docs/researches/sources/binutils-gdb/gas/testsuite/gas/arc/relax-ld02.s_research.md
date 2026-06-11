# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-ld02.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-ld02.s`
Purpose: load relaxation all the way to `ld_s`. Important symbols/config: `ld r1,[r2,@.L1@pcl]`. Dependencies: short-form load relaxer plus register constraint awareness. Integration role: checks code-density relaxation path. Risks/study: chosen registers make short form legal.
