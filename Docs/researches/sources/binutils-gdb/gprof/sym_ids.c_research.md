# Research: sources/binutils-gdb/gprof/sym_ids.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/sym_ids.c`
Purpose: parses symbol-selection specs from CLI options and materializes inclusion/exclusion symbol tables and arc filters.

Important symbols: `sym_id_add`, `sym_id_parse`, `sym_id_arc_is_present`, internal `struct sym_id` and `struct match`, global `syms[NUM_TABLES]`, plus parsing helpers for `FILENAME:(FUNC|LINE)` and `SPEC/SPEC` arc syntax. Matching can target file, line, or symbol name, stripping the target ABI’s leading symbol prefix during comparison.

Dependencies/integration: depends on the finalized main symbol table, `source_file_lookup_name`, `arc_add`, `arc_lookup`, and `core_bfd`. It populates tables later used by histogram/call-graph filtering.

Risks/study notes: matching is exact-string, not pattern-based. Arc-id tables are built in two passes and can expand large if the user specifies broad selectors. Nonexistent files are represented by a sentinel `Source_File`.
