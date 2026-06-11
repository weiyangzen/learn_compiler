# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/index.cc

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/index.cc`
Simple C++ index-saving testcase defining unscoped enum `E`, scoped enum `EC`, and globals `e_value`/`ec_value`. These two enum forms are the key symbols; the file’s integration role is ensuring index generation preserves both classic and `enum class` type/value names.
