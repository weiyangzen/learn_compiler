# Research: sources/binutils-gdb/gdb/python/py-all-events.def

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-all-events.def`
- X-macro inventory for Python event registries. `GDB_PY_DEFINE_EVENT(name)` is expanded by includers to declare or instantiate per-event slots.
- Enumerates the event channels exposed under `gdb.events`, including lifecycle, inferior/thread, breakpoint, connection, progspace, TUI, and corefile notifications.
- Integration role: shared single source of truth for registry fields in [`py-events.h`] and module population in [`py-evts.c`].
- Risk/study note: adding or renaming an event here changes the public Python event surface and must stay aligned with actual event type objects and emitters elsewhere.
