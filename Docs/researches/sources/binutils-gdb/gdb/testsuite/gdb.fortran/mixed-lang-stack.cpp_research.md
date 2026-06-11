# Research: sources/binutils-gdb/gdb/testsuite/gdb.fortran/mixed-lang-stack.cpp

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.fortran/mixed-lang-stack.cpp`
C++ leg of the mixed-language stack chain, centered on `derived_type` with multiple inheritance and `extern "C"` bridge `mixed_func_1e` that eventually calls Fortran `mixed_func_1h_`. Its role is to place richer C++ object layout and call frames between Fortran frames; the notable dependency is the cross-language ABI and object-copy semantics when `derived_type` is passed by value into `mixed_func_1g`.
