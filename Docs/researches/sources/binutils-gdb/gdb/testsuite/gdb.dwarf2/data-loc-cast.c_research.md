# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/data-loc-cast.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/data-loc-cast.c`
Purpose: constructs structured storage for tests around data-location expressions, array bounds, and type casting. `g_outer_var` contains an “associated” array descriptor backed by a 100-element buffer and a “non-associated” descriptor using `NULL`/`INT_MAX`.
Important symbols/configuration: `ARRAY_SIZE`, `uintptr_t`, `struct array_type`, `struct outer_type`, `g_outer_var_assoc_data`, `g_outer_var`. Dependencies/integration: companion DWARF likely reinterprets these descriptors as Ada-like arrays with computed bounds. Risks/study notes: comments highlight a past bug class where GDB confused the size of the `.assoc` field with the size of the array it describes.
