# Research: sources/binutils-gdb/gdb/async-event.h

Source group: `group-000283-af2011777a3b`
Grouped report: `Docs/researches/groups/group-000283-af2011777a3b_research.md`

## `sources/binutils-gdb/gdb/async-event.h`
- Purpose: public declarations for async signal/event handler creation and marking.
- Important symbols: opaque `async_signal_handler` and `async_event_handler`, callback typedefs `sig_handler_func` and `async_event_handler_func`, plus the lifecycle/marking APIs.
- Dependencies: `gdbsupport/event-loop.h` for `gdb_client_data` and surrounding event-loop types.
- Integration role: this is the small API surface consumed by other GDB subsystems that need deferred work without exposing list internals from `async-event.c`.
- Risks/study notes: the header documents an important semantic split: async event callbacks must clear their own marked state if they no longer need re-invocation, while signal handlers are cleared by the invocation path.
