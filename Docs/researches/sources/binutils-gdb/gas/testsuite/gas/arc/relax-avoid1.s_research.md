# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-avoid1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-avoid1.s`
Purpose: anti-relaxation test. Important symbols/config: data in `.rodata`, code does `mov r4,@.LC2`. Dependencies: relaxer must avoid transforming symbol loads when semantics/section locality disallow it. Integration role: guards against overaggressive optimization. Risks/study: placement across sections is deliberate.
