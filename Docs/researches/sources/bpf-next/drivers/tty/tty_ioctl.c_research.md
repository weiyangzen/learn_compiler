# Research: sources/bpf-next/drivers/tty/tty_ioctl.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/tty_ioctl.c`
- Implements non-job-control tty ioctls, mostly termios mutation/query, flow control, flush, and legacy `termio`/`sgtty` compatibility.
- Important symbols: `tty_chars_in_buffer()`, `tty_write_room()`, `tty_driver_flush_buffer()`, `tty_unthrottle()`, `tty_set_termios()`, `set_termios()`, `tty_mode_ioctl()`, `tty_perform_flush()`, `n_tty_ioctl_helper()`. The weak user/kernel conversion helpers define the ABI edge for `termio`, `termios`, and `termios2`.
- Risks/study notes: concurrency is shaped by `termios_rwsem` plus `atomic_write_lock`; the legacy ioctl paths preserve old ABI behavior and quirks. `ADDRB` is explicitly excluded from generic termios updates, so RS485-style behavior is intentionally delegated elsewhere.
