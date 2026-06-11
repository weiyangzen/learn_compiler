# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-b.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-b.s`
Purpose: branch relaxation coverage. Important symbols/config: spaced labels `foo`/`bar`, `bl @foo`, `b @foo`, plus filler instruction. Dependencies: branch relaxer choosing short/long forms. Integration role: validates branch-size optimization and address recalculation. Risks/study: alignment pads make distance deterministic.
