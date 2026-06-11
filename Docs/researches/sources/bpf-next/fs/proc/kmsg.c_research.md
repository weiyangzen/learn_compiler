# Research: sources/bpf-next/fs/proc/kmsg.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/kmsg.c`
- Purpose: exposes kernel log consumption via `/proc/kmsg`.
- Important symbols/config: `kmsg_open/release/read/poll`, `kmsg_proc_ops`, `proc_kmsg_init()`. The entry is marked permanent through `PROC_ENTRY_PERMANENT`.
- Dependencies/integration: all operations forward to `do_syslog(..., SYSLOG_FROM_PROC)` and use `log_wait` for poll.
- Risks/study notes: semantics are entirely tied to syslog internals. Nonblocking read returns `-EAGAIN` when unread size is zero; poll readiness is based on unread log size, not file position.
