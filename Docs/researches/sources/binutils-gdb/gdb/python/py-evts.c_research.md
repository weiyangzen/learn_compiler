# Research: sources/binutils-gdb/gdb/python/py-evts.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-evts.c`
- Builds the `_gdbevents` Python module and populates it with one `EventRegistry` per name from `py-all-events.def`.
- Important symbols: `EventModuleDef`, `add_new_registry`, `gdbpy_events_mod_func`.
- Dependencies: registry constructor from `py-evtregistry.c`, global `gdb_py_events`.
- Integration role: module bootstrap that materializes the Python-visible `gdb.events` namespace backend.
- Study note: this file only creates registries; payload types and actual emission logic live elsewhere.
