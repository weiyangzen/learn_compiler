# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/breakpoint.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/breakpoint.py`
- Purpose: implements DAP breakpoint requests plus breakpoint-created/changed/removed event forwarding.
- Important symbols/config: `_breakpoint_map` memoizes breakpoints by kind/spec for DAP “replace full set” semantics; `_set_breakpoints` reuses compatible breakpoints while reapplying `condition` and `hitCondition`; `_PrintBreakpoint` implements DAP logpoints by interpolating `{expr}` fragments on stop.
- Dependencies/integration/risks: uses `gdb.Breakpoint`, breakpoint events, MI `-catch-*` for exception breakpoints, `parse_and_eval`, `make_source`, and request/capability decorators; mutates spec dicts in place via `_remove_entries`, treats “no objfiles yet” as pending, only reports the first location of multi-location breakpoints, and exception-breakpoint handling depends on MI result shape.
