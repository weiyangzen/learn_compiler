# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-add01.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-add01.s`
Purpose: relaxation test from long `add ... @pcl` to shorter encoding. Important symbols/config: `.cpu EM`, label distance engineered with `nop` and `.align`. Dependencies: ARC instruction relaxation and PCL relocation range analysis. Integration role: ensures optimizer shrinks eligible add-immediate forms. Risks/study: file structure, not instruction semantics, is what matters.
