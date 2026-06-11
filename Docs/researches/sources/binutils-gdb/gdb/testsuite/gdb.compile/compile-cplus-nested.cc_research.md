# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-nested.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-nested.cc`
Nested-class fixture where `A::get()` instantiates `A::Inner1` and `A::Inner1::Inner2` and returns both inner `a_` fields. The comment notes that using the nested definition path is important because it exercises a distinct debugger code path. Integration role is compiled-expression access to nested private types; risk is debug-name qualification.
