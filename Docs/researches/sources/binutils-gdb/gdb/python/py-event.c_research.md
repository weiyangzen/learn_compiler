# Research: sources/binutils-gdb/gdb/python/py-event.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-event.c`
- Core event-object implementation: allocation, dictionary-backed attributes, and listener dispatch.
- Important symbols: `event_object` type, `create_event_object`, `evpy_add_attribute`, `evpy_emit_event`, `evpy_dealloc`.
- Dependencies: event registry type from `py-events.h`, dict-wrapper helpers, Python callback invocation.
- Integration role: common substrate for all concrete event objects and all event emissions.
- Risks/study notes: `evpy_emit_event` deliberately keeps iterating after callback failures, printing stacks but not aborting the broadcast. It snapshots the callback list first to tolerate disconnects during iteration.
