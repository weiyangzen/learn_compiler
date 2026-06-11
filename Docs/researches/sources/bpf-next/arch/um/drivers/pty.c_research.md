# Research: sources/bpf-next/arch/um/drivers/pty.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/pty.c`
Purpose: `pty:` and `pts:` channel backends for host pseudo-terminals.

Important symbols/configuration: `pty_chan_init()` stores announce callback/device/raw state; `pts_open()` uses `get_pty()` and `ptsname()`; `pty_open()` scans legacy `/dev/pty[pqrs][0-f]` masters via `getmaster()`; both announce assigned devices when requested.

Dependencies/integration: registered as `pty_ops` and `pts_ops` in `chan_kern.c`.

Risks/study notes: the legacy PTY scan exists for older systems and is host-environment-sensitive. `ptsname(fd)` result is copied into owned storage, which avoids later libc pointer lifetime issues.
