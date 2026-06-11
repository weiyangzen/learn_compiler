# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-mov01.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-mov01.s`
Purpose: `mov` immediate relaxation to `s12`. Important symbols/config: `.cpu EM`, expression `@.L1 - .`. Dependencies: immediate-range relaxer for move. Integration role: validates shrink from limm to shorter signed-immediate encoding. Risks/study: simple but common optimization path.
