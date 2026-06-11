# Research: sources/binutils-gdb/gdb/python/py-newobjfileevent.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-newobjfileevent.c`
- Purpose: constructs and emits Python events for new objfiles, freeing objfiles, and clearing all objfiles in a program space.
- Important symbols: `create_new_objfile_event_object`, `create_free_objfile_event_object`, `create_clear_objfiles_event_object`; public emitters `emit_new_objfile_event`, `emit_free_objfile_event`, `emit_clear_objfiles_event`.
- Dependencies: event helpers, objfile/progspace wrapper constructors, and listener registry checks from `py-event.h`.
- Integration role: support layer used by observer callbacks in `py-inferior.c` so Python listeners get object-file lifecycle notifications.
- Risks: wrapper creation can fail if the underlying objfile/progspace cannot be converted; per-event payload field names differ (`new_objfile`, `objfile`, `progspace`) and are part of the exposed API.
- Study notes: useful as a reference for how GDB maps native lifecycle events into lightweight Python event schemas.
