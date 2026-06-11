# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-child.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-child.c`
Large MI varobj corpus covering structs, unions, enums, arrays, function pointers, nested anonymous aggregates, multi-level pointers, reference-like topologies, locals, blocks, special types, and embedded MI test directives inside comments. Its role is exhaustive child enumeration/update/deletion coverage, with key symbols like `weird_struct`, `_struct_n_pointer`, `do_children_tests`, and `do_child_deletion`; main risks are optimizer interaction and the fact that the embedded MI-script comments implicitly couple debugger expectations to exact field names and ordering.
