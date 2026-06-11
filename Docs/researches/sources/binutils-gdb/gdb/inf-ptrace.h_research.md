# Research: sources/binutils-gdb/gdb/inf-ptrace.h

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/inf-ptrace.h`
- Purpose: abstract ptrace target declaration layered on top of `inf_child_target`.
- Important symbols/configuration: class `inf_ptrace_target`, async event-pipe helpers, `detach_success`, pure virtual `post_startup_inferior`, and optional `get_ptrace_pid`.
- Dependencies: `event-pipe` plus `inf-child.h`.
- Integration role: codifies the common ptrace backend API while leaving target-specific startup quirks to derived classes.
- The async model is explicit: `is_async_p` and `async_wait_fd` are driven solely by whether `m_event_pipe` is open, and SIGCHLD handlers can notify the event loop through `async_file_mark_if_open`.
- Risks/study notes: subclasses must get `post_startup_inferior` right to avoid spurious early fork/vfork events during shell-mediated startup.
