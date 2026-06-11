# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/globalvars.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/globalvars.py`
- Purpose: builds DAP scope objects for static/global variables associated with a frame’s compilation unit.
- Important symbols/config: `_Globals` subclasses `BaseReference`; `get_global_scope` starts from `frame.inferior_frame().block().static_block`, walks superblocks, filters `sym.is_variable and not sym.is_artificial`, and memoizes by block object.
- Dependencies/integration/risks: uses `.sources.make_source`, `.varref.BaseReference`, and clears cache on `gdb.events.cont`; returned symbol ordering follows block iteration order, and scope aggregation spans static plus enclosing/global blocks without deduplication.
