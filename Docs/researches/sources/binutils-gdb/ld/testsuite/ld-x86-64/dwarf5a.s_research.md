# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarf5a.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarf5a.s`
GCC-generated x86-64 DWARF5 assembly for `main` using global `global` and calling `foo(1)`/`foo(2)`. Key symbols include `.debug_info`, `.debug_loclists`, `.debug_rnglists`, and modern DWARF5 constructs like `DW_TAG_call_site`; runtime code is secondary. Integration is linker handling of DWARF5 ranges/location lists and symbol relocations. Study note: compare with `dwarf4.s` to see the DWARF4->DWARF5 structural shift.
