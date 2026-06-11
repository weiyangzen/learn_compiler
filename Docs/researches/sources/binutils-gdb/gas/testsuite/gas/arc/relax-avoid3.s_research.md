# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-avoid3.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-avoid3.s`
Purpose: anti-relaxation for weak-symbol branch. Important symbols/config: local `test` later marked `.weak`, branch `b test`. Dependencies: relaxer/linker interaction with weak binding. Integration role: prevents local-branch shrinking that would break symbol interposition semantics. Risks/study: weak binding is the key condition.
