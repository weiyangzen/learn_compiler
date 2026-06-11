# Research: sources/binutils-gdb/gdb/inf-loop.c

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/inf-loop.c`
- Purpose: event-loop bridge for inferior events, dispatching registered inferior notifications into synchronous stop/completion handling.
- Important symbols/configuration: `inferior_event_handler`, `INF_REG_EVENT`, and `INF_EXEC_COMPLETE`.
- Dependencies: ties together infrun, async event loop, interpreter/UI state, breakpoint command execution, and language/frame-change checks.
- Integration role: on execution completion it disables target async callbacks in all-stop mode, runs inferior continuations, and then executes deferred breakpoint actions if the UI is async.
- Error-handling policy is intentional: breakpoint-command exceptions are propagated only when the prompt is blocked; otherwise they are printed and swallowed to avoid disrupting unrelated interactive input.
- Risks/study notes: behavior depends on global execution mode (`non_stop`, `current_ui->async`, `target_can_async_p`), so this is a control-plane file rather than a target/ABI file.
