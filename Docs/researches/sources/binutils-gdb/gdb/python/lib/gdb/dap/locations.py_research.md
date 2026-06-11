# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/locations.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/locations.py`
- Purpose: implements DAP `breakpointLocations` by querying source lines from MI.
- Important symbols/config: decodes source path, imports line numbers, calls `-symbol-list-lines`, filters to the requested inclusive line range, and returns sorted unique lines.
- Dependencies/integration/risks: depends on `.sources.decode_source`, `.server` line conversion helpers, and `.startup.exec_mi_and_log`; only line positions are reported, not columns or multiple locations per line.
