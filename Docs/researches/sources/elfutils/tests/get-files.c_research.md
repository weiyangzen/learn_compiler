# Research: sources/elfutils/tests/get-files.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/get-files.c`
Purpose: enumerates source directories/files per CU and confirms `dwarf_getsrcfiles` does not eagerly parse line tables. Important symbols: CU loop via `dwarf_nextcu`; `dwarf_getsrcfiles`, `dwarf_getsrcdirs`, and `dwarf_filesrc` drive output; `die->cu->lines != NULL` is treated as failure. Dependencies: `libdw`, `libelf`, internal `libdwP.h`. Integration role: baseline source-file table traversal test across all CUs in each input object. Risks/study notes: internal-structure dependency makes it brittle to libdw internals; `open` is unchecked; output mixes CU metadata and file lists for manual comparison.
