# Research: sources/binutils-gdb/gdb/python/py-event-types.def

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-event-types.def`
- X-macro definition list for Python event *types*, separate from event registries.
- Each entry provides internal name, Python class name, docstring, and base type, e.g. `breakpoint -> BreakpointEvent : stop_event_object_type`.
- Integration role: shared catalog for declaring/generated event `PyTypeObject`s in a consistent way across the event subsystem.
- Risk/study note: registry names in `py-all-events.def` and type names here are related but not identical; additions need coordination across emitters, registries, and generated classes.
