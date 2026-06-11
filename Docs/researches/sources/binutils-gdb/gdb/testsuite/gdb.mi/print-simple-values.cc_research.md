# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/print-simple-values.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/print-simple-values.cc`
C++ testcase for `PRINT_SIMPLE_VALUES` policy around scalars vs non-scalars and references/rvalue references. Key types are `struct s` and `union u`, and function `f` mixes plain ints, arrays, structs, unions, and references to each; `main` populates representative values including temporary array/aggregate arguments. Depends on C++ reference semantics. Study focus is argument classification: scalar refs should print simply, non-scalar refs should not.
