# Research: sources/elfutils/tests/get-pubnames.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/get-pubnames.c`
Purpose: exercises `dwarf_getpubnames` callback iteration over public-name entries. Important symbols: global `globcnt` numbers entries; `callback` prints `Dwarf_Global` name, DIE offset, and CU offset, then resolves both referenced DIEs. Dependencies: `dwarf_getpubnames`, `dwarf_offdie`, `dwarf_diename`. Integration role: validates `.debug_pubnames` traversal and offset-to-DIE resolution. Risks/study notes: aborts iteration on the first bad DIE reference, uses a global counter, and depends on the legacy pubnames section being present.
