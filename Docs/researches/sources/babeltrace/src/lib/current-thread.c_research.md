# Research: sources/babeltrace/src/lib/current-thread.c

Source group: `group-000022-7a6b2b5baa8b`
Grouped report: `Docs/researches/groups/group-000022-7a6b2b5baa8b_research.md`

## `sources/babeltrace/src/lib/current-thread.c`
- Purpose: manages per-thread library error state and provides exported helpers to append error causes from different actor types.
- Important symbols: thread-local `thread_error`, `bt_current_thread_take_error`, `bt_current_thread_clear_error`, `bt_current_thread_move_error`, internal `try_create_thread_error()`, and four `bt_current_thread_error_append_cause_from_*()` variants.
- Dependencies: thread-local storage, error object creation/destruction/append APIs, library assertion macros, function-status codes, public actor types (`component`, `component class`, `message iterator`).
- Integration role: this is the plumbing that lets library code accumulate structured error causes on the current thread before surfacing them to API users.
- Risks: thread-local state means ownership must be moved/cleared carefully; append helpers create the thread error lazily, so allocation failure converts ordinary reporting into memory-error status; functions assume callers obey actor-type-specific contracts.
- Study notes: the “take/move/clear” trio defines the lifetime protocol; many assertion macros in `assert-cond.h` also consult this thread-local error to enforce no-error pre/postconditions.
