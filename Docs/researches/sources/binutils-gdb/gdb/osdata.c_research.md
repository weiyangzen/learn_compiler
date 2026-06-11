# Research: sources/binutils-gdb/gdb/osdata.c

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/osdata.c`
Purpose: fetches and parses target-provided XML OS data and renders it through `ui_out` for `info os`. Important symbols: `osdata_parse`, `get_osdata`, `get_osdata_column`, `info_osdata`, Expat callback helpers (`osdata_start_*`, `osdata_end_column`), and `INIT_GDB_FILE (osdata)`. Dependencies/integration: uses `target_get_osdata`, `xml-support`, `ui_out`, and CLI registration; with no Expat it degrades to a warning-only stub. Risks/study notes: XML schema is intentionally simple (`osdata`/`item`/`column`); error handling distinguishes empty target replies from parse failure; CLI hides a `Title` column in one special case while MI preserves it.
