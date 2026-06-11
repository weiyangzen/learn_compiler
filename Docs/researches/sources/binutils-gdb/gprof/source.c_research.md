# Research: sources/binutils-gdb/gprof/source.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/source.c`
Purpose: tracks source files referenced by debug info and emits annotated source output.

Important symbols: globals `create_annotation_files`, `src_search_list`, `first_src_file`; lookup helpers `source_file_lookup_path/name`; `annotate_source` opens the source file, searches alternative paths/name-only matches, and writes annotated output either to stdout or `*-ann` files.

Dependencies/integration: uses `Search_List`, filename helpers, `first_output`, and user option flags like `print_path`. The annotation callback is injected by higher-level output code.

Risks/study notes: source resolution is heuristic and may fall back from full path to basename. Output file creation has DOS-specific collision logic for 8.3 filenames. Missing source is non-fatal for annotation requests but reported to stderr.
