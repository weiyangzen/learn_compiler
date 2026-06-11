# Research: sources/binutils-gdb/gdb/thread-fsm.h

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/thread-fsm.h`
Purpose: abstract interface for per-thread execution-command finite-state machines such as `finish`/stepping logic. Important symbols: `return_value_info`, abstract class `thread_fsm`, virtual hooks `clean_up`, `should_stop`, `return_value`, `should_notify_stop`, and success tracking via `finished` plus `do_async_reply_reason`. Dependencies: MI async reply enums, `interp`, `thread_info`, `type`, `value`, and GDB assertion macros. Integration: lets infrun associate command-specific state and cleanup with a thread while keeping stop/resume policy pluggable. Risks/study notes: subclasses must set `finished` before `async_reply_reason()` is queried, and target cleanup is intentionally separated from destruction, so lifecycle mistakes can leak internal breakpoints or other target resources.
