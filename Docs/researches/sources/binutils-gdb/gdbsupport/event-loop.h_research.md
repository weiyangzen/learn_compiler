# Research: sources/binutils-gdb/gdbsupport/event-loop.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/event-loop.h`
Declares the event loop API and the client contracts around it. Important pieces are `handler_func`, `timer_handler_func`, `gdb_do_one_event`, fd/timer registration, required client hooks for async signal/event handling and exception handling, plus `debug_event_loop_kind` and debug macros.
