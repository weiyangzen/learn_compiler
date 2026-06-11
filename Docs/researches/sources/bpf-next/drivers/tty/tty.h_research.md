# Research: sources/bpf-next/drivers/tty/tty.h

Source group: `group-003391-4ba711d8a632`
Grouped report: `Docs/researches/groups/group-003391-4ba711d8a632_research.md`

## `sources/bpf-next/drivers/tty/tty.h`
Purpose: internal TTY-core header exposing non-UAPI helpers, lock-order metadata, auditing hooks, line-discipline helpers, buffer helpers, and core function prototypes shared by `drivers/tty/*`.

Important symbols/configuration:
- Logging helpers: `tty_msg`, `tty_debug`, `tty_notice`, `tty_warn`, `tty_err`, `tty_info_ratelimited`.
- Lock subclass enum: `TTY_LOCK_NORMAL`, `TTY_LOCK_SLAVE` for nested pty locking.
- Flow-state enum: `enum tty_flow_change` with `TTY_FLOW_NO_CHANGE`, `TTY_THROTTLE_SAFE`, `TTY_UNTHROTTLE_SAFE`.
- Memory-order helpers: `__tty_set_flow_change()` vs `tty_set_flow_change()`; the latter adds `smp_mb()`.
- Large set of internal prototypes for ldisc, buffering, open/release, ioctl, session handling, and write locking.
- Audit hooks compile to no-ops unless `CONFIG_AUDIT`.

Dependencies:
- Assumes full TTY core types (`tty_struct`, `tty_port`, `tty_driver`, `tty_ldisc`) and kernel locking/printk APIs.

Integration role:
- Shared contract between TTY core implementation files such as `tty_buffer.c`, `tty_audit.c`, and other internal callers.
- Encodes lock-order expectations for pty master/slave nesting and flow-control state publication.

Risks:
- This is a private header; consumers must obey the documented lock ordering and memory-barrier semantics.
- `tty_set_flow_change()`’s barrier implies paired readers elsewhere; misuse of the non-barrier form can create hard-to-see races.

Study notes:
- The most informative part is the comments on nested lock subclasses; they explain core TTY lock hierarchy better than the prototypes do.
- Audit helpers are intentionally stubbed out under `!CONFIG_AUDIT`, so callers should not depend on side effects.
