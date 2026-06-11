# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-param-dwarf5.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-param-dwarf5.c`
Purpose: readable source for the DWARF 5 parameter-entry-value testcase. Important symbols: global `volatile int vv`, `foo` with local `a/b/c` and `vv++; /* break-here */`, `bar` combining three `foo` calls, and `main` returning `bar(10)`. Dependencies: plain C only. Integration role: semantic reference for the hand-kept DWARF 5 assembly snapshot. Risks/study notes: optimization is essential to the actual debugger test, so the C file by itself is simpler than the emitted fixture.
