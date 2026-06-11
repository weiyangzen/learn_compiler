# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dup-psym.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dup-psym.S`
Purpose: hand-authored DWARF-2 test with one CU and one function, used in duplicate partial-symbol scenarios. It includes minimal code plus `.debug_info`, `.debug_abbrev`, and `.debug_line`.
Important symbols/configuration: `func_cu1`, CU name `foo/file1.txt`, comp dir `/tmp/dup`, and explicit line-table directory/file entries. Dependencies/integration: GDB’s psymtab builder uses these names/paths to detect duplicate symbol situations. Risks/study notes: despite the filename, the shown snippet only defines one CU; duplication likely comes from the harness combining objects.
