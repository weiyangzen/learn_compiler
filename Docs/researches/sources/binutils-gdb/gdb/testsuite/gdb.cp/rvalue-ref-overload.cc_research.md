# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/rvalue-ref-overload.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/rvalue-ref-overload.cc`
Purpose: overload-resolution fixture for lvalue vs rvalue references and `const` combinations. Important pieces are `foo_lval_ref`, `foo_rval_ref`, overloaded constructors/methods on `foo`, helper overload set `f(int&)`, `f(const int&)`, `f(int&&)`, plus `g(int&&)` for illegal-binding contrast; depends on `<utility>`. Study note: the comments encode expected overload picks, which are the debugger-facing assertions.
