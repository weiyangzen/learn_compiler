# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/ptype-offsets-c.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/ptype-offsets-c.c`
Purpose: C-specific `ptype /o` offset/layout test focused on flexible array members, including a nested flexible-array-containing struct. Key symbols: `struct flexible_array_member { int an_int; int fam[]; }`, `struct nested_flexible_array_member`, and stack instances `fam`/`nfam` in `main()`. Dependencies/integration: standalone; this complements the richer C++ offset test in the next file. Risks/study notes: flexible array members are layout edge cases, especially when nested, so this file is useful for checking how GDB reports incomplete trailing storage.
