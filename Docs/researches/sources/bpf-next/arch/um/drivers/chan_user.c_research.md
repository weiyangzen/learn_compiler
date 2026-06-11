# Research: sources/bpf-next/arch/um/drivers/chan_user.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/chan_user.c`
Purpose: host-side generic channel helpers plus SIGWINCH relay support.

Important symbols/configuration: `generic_read`/`generic_write` normalize host syscalls to UML error conventions; `generic_console_write()` temporarily relaxes tty output mode so `\n` behaves correctly; `register_winch()` and the `winch_thread()`/`winch_tramp()` path create a helper thread that converts host `SIGWINCH` events into a file-descriptor-driven notification channel.

Dependencies/integration: used by most channel backends (`fd`, `null`, `port`, `pty`, `tty`). Depends on `os_*`, `run_helper_thread`, and winch IRQ registration supplied elsewhere.

Risks/study notes: `generic_write()` only retries short writes after signal interruption; nonblocking short-write handling relies on caller behavior. The SIGWINCH bridge uses helper-thread/session control and pipe synchronization, so failures there silently degrade resize support rather than basic I/O.
