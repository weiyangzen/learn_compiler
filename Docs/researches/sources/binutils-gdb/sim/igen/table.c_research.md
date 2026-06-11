# Research: sources/binutils-gdb/sim/igen/table.c

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/igen/table.c`
- Purpose: parses `igen` table files into `table_entry` records, supporting colon-separated records, tab/code blocks, include stacking, and CPP-style line remapping.
- Key symbols: `table_push` loads entire files into memory and chains nested includes via `open_table.parent`; `table_read` is the core parser; `table_print_code` re-emits code entries while rewriting `{bit:field}` syntax to underscore-delimited identifiers; debug helpers dump parsed entries.
- Dependencies/integration: uses `misc` for allocation/assertions/diagnostics and `lf` for output; exported API declared in `table.h`.
- Risks: parser is destructive and mutates the loaded buffer in place; memory ownership is loose and apparently never freed; parsing is sensitive to exact newline/indent conventions; several checks use `'0'` where `'\0'` was likely intended, so malformed-input handling merits scrutiny.
- Study notes: this file is central to understanding how `igen` consumes architecture description tables; focus on the three entry modes in `table_read` and how `pseudo_line` tracks remapped diagnostics.
