# Research: sources/binutils-gdb/gdb/python/py-exitedevent.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-exitedevent.c`
- Emits `gdb.ExitedEvent` objects when an inferior exits.
- Important flow: `create_exited_event_object` optionally adds `exit_code`, always adds `inferior`; `emit_exited_event` checks listeners then dispatches.
- Dependencies: generic event helpers, inferior-to-Python conversion.
- Integration role: small, focused bridge from inferior exit notifications into Python observers.
- Study note: exit code is optional by design, so Python consumers must handle events with only an `inferior` attribute.
