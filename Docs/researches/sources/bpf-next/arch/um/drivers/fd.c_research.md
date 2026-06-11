# Research: sources/bpf-next/arch/um/drivers/fd.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/fd.c`
Purpose: `fd:` channel backend that binds a UML line/console directly to an existing host file descriptor.

Important symbols/configuration: `struct fd_chan` stores fd number, raw-mode flag, saved termios, and printable name; `fd_init()` parses `:N`; `fd_open()` optionally switches the tty to raw mode; `fd_close()` restores termios; `fd_ops` advertises window-size and winch support.

Dependencies/integration: plugged into `chan_table[]` in `chan_kern.c` and uses generic channel helpers.

Risks/study notes: `fd_open()` returns the original fd rather than duplicating it, so ownership/lifetime assumptions matter. Raw-mode restoration is best-effort and only applied to tty fds.
