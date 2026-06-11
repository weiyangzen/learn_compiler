# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-add02.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-add02.s`
Purpose: relaxation test using expression `@.L1 - .` instead of explicit `@pcl`. Important symbols/config: same target CPU and layout. Dependencies: relaxation on arithmetic expressions equivalent to PCL-relative relocations. Integration role: ensures assembler recognizes alternative syntax. Risks/study: compare with `relax-add01.s`.
