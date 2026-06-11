# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/subtypes.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/subtypes.cc`
Purpose: runtime driver for local classes, template subtypes, and `Outer`. It defines local structs `Foo`/`Bar`/`Baz` inside `main`, constructs `Outer`, mutates `o.e`, and calls `foobar<int>`/`foobar<char>`. Study note: it intentionally mixes local, nested, template, and scoped-enum types in one frame.
