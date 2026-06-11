# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-inline.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-inline.c`
Purpose: source counterpart for the inline entry-value fixture. Important symbols: volatile `v`, `fn1`, `fn2` with `/* break-here */`, noinline `fn3`, and `main`; `fn2` conditionally transforms `y` and calls `fn1` twice. Dependencies: none beyond ordinary C. Integration role: documents the intended source semantics that the `.S` file encodes after optimization and inlining. Risks/study notes: the interesting entry-value behavior comes from optimized debug info, not from the plain C alone.
