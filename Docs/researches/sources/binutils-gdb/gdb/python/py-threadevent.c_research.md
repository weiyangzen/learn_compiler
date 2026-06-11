# Research: sources/binutils-gdb/gdb/python/py-threadevent.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-threadevent.c`
- Purpose: thread-related Python event helpers.
- Important symbols: `py_get_event_thread` resolves the event thread in non-stop mode and otherwise returns `None`; `create_thread_event_object` adds `inferior_thread`; `emit_thread_exit_event` emits `thread_exited`.
- Dependencies: event framework, inferior/thread runtime, `non_stop` execution mode.
- Integration role: shared helper layer for stop and thread lifecycle events.
- Risks: in non-stop mode, failing to resolve the thread is an error; in all-stop mode callers receive `None` instead of a concrete thread object by design.
- Study notes: stop-event creation in `py-stopevent.c` depends on these helpers for consistent thread attachment.
