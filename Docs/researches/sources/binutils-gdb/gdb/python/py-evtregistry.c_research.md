# Research: sources/binutils-gdb/gdb/python/py-evtregistry.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-evtregistry.c`
- Implements `gdb.EventRegistry`, the listener container behind `gdb.events.*`.
- Main API: `connect`, `disconnect`, `create_eventregistry_object`, `evregpy_no_listeners_p`; global `gdb_py_events` instance lives here.
- Dependencies: Python list operations, `py-events.h`, generic type setup.
- Integration role: lightweight observer list used by all event emitters to check for listeners and dispatch callbacks.
- Risks/study notes: `disconnect` silently succeeds if the function is absent. No deduplication is enforced, so repeated `connect` calls can register the same callable multiple times.
