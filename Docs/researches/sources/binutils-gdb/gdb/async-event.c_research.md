# Research: sources/binutils-gdb/gdb/async-event.c

Source group: `group-000283-af2011777a3b`
Grouped report: `Docs/researches/groups/group-000283-af2011777a3b_research.md`

## `sources/binutils-gdb/gdb/async-event.c`
- Purpose: deferred-execution infrastructure for GDB’s event loop. It separates async-signal-safe marking from later handler execution on the main loop.
- Important symbols: internal `async_signal_handler` and `async_event_handler` structs, handler lists, `async_signal_handlers_serial_event`, and APIs `create_*`, `mark_*`, `clear_*`, `invoke_async_signal_handlers`, `check_async_event_handlers`, `delete_*`.
- Dependencies: `ser-event.h` for wakeup fd/serial events, `top.h` for debug logging, `ui.h` for `current_ui`/`main_ui`, and event-loop debug helpers from included headers.
- Integration role: signal handlers call `mark_async_signal_handler`, which sets a ready flag and wakes the event loop via `serial_event_set`; the main loop later calls `invoke_async_signal_handlers`. Non-signal async sources use `mark_async_event_handler` and are polled with `check_async_event_handlers`.
- Risks: both handler registries are global linked lists with no visible locking, so correctness depends on GDB’s threading/signal model. `check_async_event_handlers` invokes only one ready event per call and does not auto-clear readiness; callbacks must clear themselves when appropriate. Signal marking intentionally uses only async-signal-safe logging paths.
- Study notes: signal-backed and generic event-backed handlers are deliberately similar but differ in wakeup strategy and current-UI handling.
