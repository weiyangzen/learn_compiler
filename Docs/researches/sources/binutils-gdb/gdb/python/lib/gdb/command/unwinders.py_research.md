# Research: sources/binutils-gdb/gdb/python/lib/gdb/command/unwinders.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/command/unwinders.py`
- Purpose: defines `info/enable/disable unwinder` commands for global, progspace, and objfile frame unwinders.
- Important symbols/config: `parse_unwinder_command_args`, `InfoUnwinder`, `do_enable_unwinder`, and enable/disable command classes; enable/disable reports affected counts.
- Dependencies/integration/risks: works with `gdb.frame_unwinders`, `progspace.frame_unwinders`, `objfile.frame_unwinders`; `do_enable_unwinder` explicitly calls `gdb.invalidate_cached_frames()` only when something changed, but `gdb.unwinder.Unwinder.enabled` setter already invalidates too, so cache invalidation is duplicated across APIs.
