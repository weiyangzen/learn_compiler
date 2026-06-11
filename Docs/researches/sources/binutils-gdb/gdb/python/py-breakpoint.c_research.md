# Research: sources/binutils-gdb/gdb/python/py-breakpoint.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-breakpoint.c`
- Major binding for `gdb.Breakpoint` and `gdb.BreakpointLocation`, including creation, mutation, event emission, and Python-defined stop conditions.
- Important symbols/config: `gdbpy_breakpoint_object`, `gdbpy_breakpoint_location_object`, `bppy_pending_object` handshake during constructor-created breakpoint installation, `stop_func = "stop"`, `pybp_debug`, live-count `bppy_live`, breakpoint/watchpoint constant tables.
- Exposed API covers validity, enable/disable, silence, thread/inferior/task scoping, ignore/hit counts, location/expression/condition/commands, type/visibility/temporary/pending flags, locations list, deletion, and location-specific fields like `address`, `source`, `function`, `thread_groups`.
- Dependencies: core breakpoint subsystem, CLI command parsing/command lists, observer framework, extension-language condition handling, Ada task validation, architecture/location parsing, event registry emission.
- Integration role: central Python-facing breakpoint object model, plus observers that attach/detach Python objects for native breakpoint lifecycle and emit `breakpoint_created/deleted/modified`.
- Risks/study notes: `local_setattro` enforces mutual exclusion between Python `stop` and other breakpoint conditions, so custom subclasses must respect that policy. Lifetime is subtle: location validity is checked by comparing owner breakpoint pointer against `bp_loc->owner`.
