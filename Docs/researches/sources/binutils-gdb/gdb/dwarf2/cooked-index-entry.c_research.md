# Research: sources/binutils-gdb/gdb/dwarf2/cooked-index-entry.c

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cooked-index-entry.c`
Purpose: implements core behavior of cooked-index entries: flag pretty-printing, name comparison/matching, full-name synthesis, language finalization, and defining-CU traversal. Important symbols: `to_string(cooked_index_flag)`, `cooked_index_entry::compare`, `matches`, `full_name`, `write_scope`, `force_set_language`, `visit_defining_cus`, plus GCC selftests for `compare`. Dependencies: DWARF tag/domain matching, language-specific naming conventions, obstacks, and selftest infrastructure. Integration role: supplies the comparison and qualification rules that make the cooked index searchable and suitable for completion. Risks/study notes: comparison intentionally treats `<` as end-of-name for template-friendly lookup; Ada linkage-name generation and parent scoping are special-cased; inlined entries may map to multiple defining CUs.
