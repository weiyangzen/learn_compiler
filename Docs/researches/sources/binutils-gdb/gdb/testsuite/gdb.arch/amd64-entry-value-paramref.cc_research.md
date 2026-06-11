# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-paramref.cc

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-paramref.cc`
Purpose: readable C++ source for the reference-parameter testcase. Important symbols: `volatile int vv, *p`, `bar(int &ref)` with `vv++; /* break-here */`, storing `p = &ref`, and returning `ref`; `main` passes local `var = 10`. Dependencies: plain C++. Integration role: validates debugger handling of C++ references as parameters and as entry values. Risks/study notes: storing `&ref` in global `p` gives the testsuite an explicit way to compare debugger-recovered reference identity.
