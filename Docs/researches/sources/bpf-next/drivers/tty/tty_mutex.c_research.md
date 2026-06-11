# Research: sources/bpf-next/drivers/tty/tty_mutex.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/tty_mutex.c`
- Legacy tty mutex glue: wraps `tty->legacy_mutex` and ties lock ownership to temporary tty kref pinning.
- Important symbols: `tty_lock()`, `tty_lock_interruptible()`, `tty_unlock()`, `tty_lock_slave()`, `tty_unlock_slave()`, `tty_set_lock_subclass()`.
- Risks/study notes: callers must remember the lock also holds a tty reference. The slave helpers depend on stable pty pairing and intentionally avoid self-locking when `tty == tty->link`.
