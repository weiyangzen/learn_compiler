# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/testranges-ia64.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/testranges-ia64.s`
Purpose: IA-64 DWARF range-list ordering regression. Key symbols/config: text labels `start/sub/end`, `.debug_ranges` entries `range_sub` then `range_cu`, and `.debug_info` referencing them out of monotonic order using IA-64 `data4.ua @secrel(...)`. Integration: tests that consumers resolve `DW_AT_ranges` by offset, not by assuming sorted order. Risks/study: the IA-64-specific relocation syntax is the only major difference from the generic version.
