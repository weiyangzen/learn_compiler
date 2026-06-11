# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-xmethods.cc

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-xmethods.cc`
C++ inferior for Python xmethod tests with namespace-scoped classes `A`, `B`, `E`, template `G<T>`, overloaded operators, virtual dispatch, and counters like `a_plus_a`, `b_geta`, `g_mul` to detect whether real C++ methods ran. `main` instantiates representative objects, including shadowed-member case `E::a` vs `A::a`, template calls, and array contents, so debugger-side xmethods can replace or emulate many member operations.
