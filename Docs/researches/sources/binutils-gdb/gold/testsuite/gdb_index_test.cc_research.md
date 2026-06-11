# Research: sources/binutils-gdb/gold/testsuite/gdb_index_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/gdb_index_test.cc`
Purpose: rich C++ debug-info generator for `--gdb-index` scanning. It defines anonymous namespaces, enums `F`/`one::G`, class `one::c1`, template `two::c2<T>`, template function `check`, anonymous-union data, and `inline_func_1`; integration is to force gold’s DWARF scanner to index namespaces, templates, ctors/dtors, inline functions, enums, and anonymous types. Risk/study: expected symbol spelling is compiler/ABI-sensitive, especially template formatting and inline emission.
