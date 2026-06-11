# Research: sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-file0-2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/dwarf-5-file0-2.s`
Purpose: explicit DWARF-5 debug-section assembly where `.file 0 "/example" "test.c"` is used inside a CU for a simple global `x`. It manually emits `.debug_info`, `.debug_abbrev`, `.debug_aranges`, and string tables. Integration role: verifies file-0 semantics and line-string references.
