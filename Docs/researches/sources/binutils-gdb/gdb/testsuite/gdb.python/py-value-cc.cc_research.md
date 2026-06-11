# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-value-cc.cc

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-value-cc.cc`
C++ inferior for Python value tests, with inheritance (`B : A`), overloaded operators, anonymous unions, typedefs, refs, pointers, and shadowed field names (`A::a` vs `B::a`). `func` materializes a wide spread of local shapes at a single breakpoint, so debugger-side tests can inspect method calls, base qualification, unions, and typedef resolution; risk is compiler/debug-info variation around optimized locals and C++ ABI details.
