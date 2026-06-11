# Research: sources/bpf-next/drivers/tty/tty_jobctrl.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/tty_jobctrl.c`
- Handles controlling-tty/session/process-group semantics for POSIX job control, plus `TIOC*` ioctls related to ctty ownership and foreground pgrp/session IDs.
- Important symbols: `__tty_check_change()`, `tty_check_change()`, `tty_open_proc_set_tty()`, `session_clear_tty()`, `tty_signal_session_leader()`, `disassociate_ctty()`, `tiocsctty()`, `tiocgpgrp()`, `tiocspgrp()`, `tiocgsid()`. It integrates with task/session state, signal delivery, and tty control fields.
- Risks/study notes: correctness depends on careful interaction between `tasklist_lock`, `sighand->siglock`, `tty->ctrl.lock`, and RCU. The code intentionally blocks write-only opens from acquiring controlling-tty privileges.
