# Research: sources/binutils-gdb/gdb/python/lib/gdb/command/frame_filters.py

Source group: `group-000339-c6ebf5ec7e8a`
Grouped report: `Docs/researches/groups/group-000339-c6ebf5ec7e8a_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/command/frame_filters.py`
Purpose: Python commands for inspecting and mutating frame-filter registration state.

Important symbols/configuration: prefix commands `set/show frame-filter`; `info frame-filter`; enable/disable helpers; priority set/show commands; completion helpers for filter dictionaries (`global`, `progspace`, `objfile`, `all`) and filter names.

Dependencies/integration: depends on `gdb.frames` helper functions such as `return_list`, `get_priority`, `set_priority`, `get_enabled`, `set_enabled`, plus global/program-space/objfile frame-filter registries.

Risks: command parsing is string-based and lightly validated; completion code assumes object-file filenames can stand in for dictionary names; output/reporting catches some exceptions only when printing, not when mutating.

Study notes: this file is operational tooling around frame filters, not filter logic itself. The layering of global, progspace, and objfile filter dictionaries mirrors the registry structure exposed in `gdb.__init__.py`.
