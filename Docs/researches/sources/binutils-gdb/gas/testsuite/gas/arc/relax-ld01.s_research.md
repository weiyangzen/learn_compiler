# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-ld01.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-ld01.s`
Purpose: load relaxation from long `ld [pcl,limm]` to shorter form. Important symbols/config: `.cpu EM`, layout around `.L1`. Dependencies: load instruction relaxer and PC-relative offset range check. Integration role: complements `add`/`sub` relax tests for memory ops. Risks/study: alignment affects whether relaxation triggers.
