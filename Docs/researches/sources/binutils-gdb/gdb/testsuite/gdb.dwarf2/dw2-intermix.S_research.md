# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-intermix.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-intermix.S`
Purpose is to test mixed DWARF unit formats: 32-bit `.debug_info` paired with a 64-bit-style `.debug_line` initial length (`0xffffffff` + 8-byte length). Important runtime and debug structure are otherwise minimal: one `func_cu1`, one CU, one line table. Integration role is graceful handling of format intermixing that standards disallow. Study note: the interesting axis is section-header encoding, not type or symbol semantics.
