# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpexplicit.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpexplicit.cc`
C++ explicit-linespec target featuring `myclass::myfunction`, loop labels `top`/`done`, and overloaded `operator,`. `main` repeatedly calls both to provide stable locations and enough executions for repeated breakpoint experiments; the key study note is that operator and label names are first-class linespec targets here.
