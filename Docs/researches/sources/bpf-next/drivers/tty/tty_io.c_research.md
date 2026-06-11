# Research: sources/bpf-next/drivers/tty/tty_io.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/tty_io.c`
- Core tty VFS/lifecycle hub: defines default termios, global driver registry, `file_operations` for normal/console/hung-up ttys, and the main open/read/write/poll/release paths.
- Important symbols: `tty_std_termios`, `tty_drivers`, `tty_mutex`, `tty_read()`/`tty_write()` via ldisc callbacks, `__tty_hangup()`, `tty_init_dev()`, `release_tty()`, `alloc_tty_struct()`, `tty_register_driver()`/`tty_register_device()`. It depends heavily on ldisc, job-control, tty_port, cdev/device, proc, and sysctl code.
- Risks/study notes: this file is mostly state-machine and lifetime management; locking spans `tty_mutex`, legacy tty lock, `ldisc_sem`, `files_lock`, `ctrl.lock`, and `termios_rwsem`. Hung-up `f_op` swapping, pty pairing, reopen rules, and termios save/restore are the highest-risk areas.
