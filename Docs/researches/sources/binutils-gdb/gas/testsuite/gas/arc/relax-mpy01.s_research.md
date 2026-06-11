# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-mpy01.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-mpy01.s`
Purpose: multiplication relaxation to PCL-relative immediate form. Important symbols/config: `.cpu EM`, `mpy r1,r5,@.L1 - .`. Dependencies: relaxer support beyond add/sub/mov. Integration role: ensures less common ALU ops participate in relaxation. Risks/study: good sign of generic relax framework coverage.
