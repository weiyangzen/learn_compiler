# Research: sources/binutils-gdb/gdb/event-top.h

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/event-top.h`
Purpose: public declarations for the event-top layer: quit handling, signal setup, readline wiring, prompt display, and a few global knobs used elsewhere in GDB.

Important symbols/configuration: `quit_handler_ftype`, global `quit_handler`, `sync_quit_force_run`, `QUIT` macro expanding to `maybe_quit()`, `catch_exceptions` template for converting thrown `gdb_exception`s back into quit flags, and `scoped_segv_handler_restore` for per-thread SIGSEGV handler override. It also exports readline wrapper entry points and state variables such as `set_editing_cmd_var` and `after_char_processing_hook`.

Dependencies/integration: includes `extension.h`, so quit-flag propagation is coupled to extension-language cooperative SIGINT support. This header is the narrow interface used by code that needs prompt/quit behavior without depending on all of `event-top.c`.

Risks: `catch_exceptions` silently converts quit exceptions into flags and returns a fallback value, so callers must be deliberate about when swallowing control-flow exceptions is acceptable. `QUIT` is macro-based and side-effectful.

Study notes: treat this header as the contract for top-level responsiveness. The most important concepts are “quit as deferred exception” and “prompt/readline control is centralized here.”
