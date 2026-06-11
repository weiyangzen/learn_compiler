# Research: sources/binutils-gdb/gdb/python/py-infevents.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-infevents.c`
- Purpose: constructs and emits Python event objects for inferior calls, memory changes, and register changes.
- Important symbols: `create_inferior_call_event_object`, `create_register_changed_event_object`, `create_memory_changed_event_object`; public emitters `emit_inferior_call_event`, `emit_memory_changed_event`, `emit_register_changed_event`.
- Dependencies: generic event helpers from `py-event.h`, frame wrapping from `frame_info_to_frame_object`, PTID conversion from `gdbpy_create_ptid_object`, and Python integer conversion helpers.
- Integration role: low-level event-construction layer called by observer callbacks in `py-inferior.c`.
- Risks: event creation failure just returns `-1`; listener checks are coarse-grained by event registry, so type-specific failures are deferred to callers.
- Study notes: this file is intentionally small; useful mainly for mapping observer inputs to Python event payload schemas.
