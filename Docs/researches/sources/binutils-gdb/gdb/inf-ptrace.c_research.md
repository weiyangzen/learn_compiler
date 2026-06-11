# Research: sources/binutils-gdb/gdb/inf-ptrace.c

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/inf-ptrace.c`
- Purpose: generic low-level ptrace-backed native target implementation, covering spawn/attach/detach/kill/resume/wait plus ptrace-based memory transfer.
- Important symbols/configuration: wrapper `gdb_ptrace`, `inf_ptrace_me`, `inf_ptrace_target::create_inferior`, `attach`, `detach_success`, `resume`, `wait`, `inf_ptrace_peek_poke`, and static `m_event_pipe`.
- Dependencies: builds on `inf_child_target`, `nat/gdb_ptrace.h`, host `ptrace`/`waitpid`/signals, thread bookkeeping, and `fork_inferior`.
- Integration role: this is the reusable ptrace transport layer for BSD-style native targets; concrete OS backends can extend it and mainly customize async/event details and post-startup behavior.
- Memory transfer prefers `PT_IO`/`PIOD_*` when available and falls back to aligned word-at-a-time `PT_READ_I`/`PT_WRITE_D`/`PT_WRITE_I`, including partial-word patching.
- `wait` includes async-race handling for `ECHILD`, ignores exited detached children, and converts host wait status through `host_status_to_waitstatus`.
- Risks/study notes: ptrace requests and semantics are platform-fragile, especially instruction-vs-data writes, thread-id selection (`get_ptrace_pid`), and async signaling through the event pipe.
