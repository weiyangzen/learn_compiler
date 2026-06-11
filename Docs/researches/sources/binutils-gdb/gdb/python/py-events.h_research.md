# Research: sources/binutils-gdb/gdb/python/py-events.h

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-events.h`
- Defines the registry-side event model rather than event payload objects.
- Important symbols: `eventregistry_object` holding `callbacks`, singleton `events_object gdb_py_events`, and per-registry fields generated from `py-all-events.def`.
- Dependencies: `command.h`, `python-internal.h`, inferior types.
- Integration role: global bookkeeping for `gdb.events.*` registries and module object storage.
- Study note: `events_object` is the central singleton tying together the Python `_gdbevents` module and C++ emitter entry points.
