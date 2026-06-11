# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarf5b.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarf5b.s`
Purpose: hand-authored GCC 14 DWARF5 test case combining optimized x86-64 code for `bar` with full `.debug_*` payloads, locviews, loclists, and call-site DIEs. Key symbols are `bar`, external `foo`/`global`, DIE labels like `.LLST0`/`.LVUS0`; it depends on DWARF consumers in `ld` handling relocations across `.debug_info`, `.debug_abbrev`, `.debug_loclists`, `.debug_aranges`, and string sections. Integration role is validating linker preservation/relocation of modern debug metadata under optimization and tail calls; main risk/study point is the intentionally nontrivial variable location model where `local` changes from memory-like source, to constant `123`, and the final assignment to `456` is optimized away.
