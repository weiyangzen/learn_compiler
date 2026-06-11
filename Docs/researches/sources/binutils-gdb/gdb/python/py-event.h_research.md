# Research: sources/binutils-gdb/gdb/python/py-event.h

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-event.h`
- Public header for the event subsystem.
- Declares all event `PyTypeObject`s via `py-event-types.def`, emit helpers (`emit_continue_event`, `emit_exited_event`, `emit_memory_changed_event`, etc.), base `event_object`, and utility helpers like `create_event_object`, `py_get_event_thread`, `evpy_add_attribute`.
- Dependencies: `py-events.h`, inferior/thread/core command types, `python-internal.h`.
- Integration role: umbrella API used by individual emitter files and event-type implementations.
- Study note: this is the contract layer; most event files are tiny because the shared creation/dispatch helpers are centralized here.
