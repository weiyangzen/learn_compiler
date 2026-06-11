# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/virtbase2.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/virtbase2.cc`
Purpose: smaller virtual-base test with typedef’d base type in the inheritance list. `derived` inherits virtually from `super` and `tbase` (`typedef base tbase`), and `foo` inherits virtually from `derived`. Study note: combines virtual inheritance with typedef-origin bases and temporary objects invoking member functions.
