# Research: sources/binutils-gdb/gdb/python/py-continueevent.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-continueevent.c`
- Emits `gdb.ContinueEvent` objects for resume/continue operations.
- Main flow: `create_continue_event_object(ptid)` builds a thread-aware event via `py_get_event_thread` and `create_thread_event_object`; `emit_continue_event` sends it to `gdb_py_events.cont`.
- Dependencies: `py-event.h`, thread/PTID support.
- Integration role: one of the small event emitters wiring core execution state changes into Python listeners.
- Study note: thread payload is mode-dependent per surrounding event framework comments; in non-stop mode it can be thread-specific.
