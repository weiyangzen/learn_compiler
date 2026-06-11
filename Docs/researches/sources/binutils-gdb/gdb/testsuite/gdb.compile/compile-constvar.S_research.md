# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-constvar.S

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-constvar.S`
Minimal assembly/debug-info fixture representing a compile-test case for a constant/global variable. The payload is not executable code but a DWARF compile unit describing external variable `constvar` with `DW_AT_const_value`, making it useful to test GDB’s expression compiler against constant debug vars. Risk is that semantics come entirely from handcrafted/generated DWARF, not runtime storage.
