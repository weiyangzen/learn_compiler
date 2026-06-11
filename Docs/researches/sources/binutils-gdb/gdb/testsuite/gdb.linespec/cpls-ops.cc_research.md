# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpls-ops.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpls-ops.cc`
Large operator-name completion fixture covering `operator()`, `operator[]`, allocation/deallocation operators, conversion operators, assignment, arrow, and a macro-generated suite of arithmetic/logical free operators in namespaces. `main` invokes selected call and array operators to keep symbols used; the main study note is that the test surface is symbol spelling/mangling breadth, not algorithmic behavior.
