# Research: sources/bpf-next/drivers/tty/tty_audit.c

Source group: `group-003391-4ba711d8a632`
Grouped report: `Docs/researches/groups/group-003391-4ba711d8a632_research.md`

## `sources/bpf-next/drivers/tty/tty_audit.c`
Purpose: per-task buffering and emission of audit records for TTY input and `TIOCSTI`, guarded by task signal-state audit flags.

Important symbols/configuration:
- Buffer object: `struct tty_audit_buf` with mutex, source `dev_t`, canonical-mode marker, fill count, and fixed `TTY_AUDIT_BUF_SIZE` data store.
- Lifecycle: `tty_audit_buf_alloc()`, `tty_audit_buf_free()`, `tty_audit_exit()`, `tty_audit_fork()`.
- Logging: `tty_audit_log()` emits `AUDIT_TTY` records containing PID/UID/loginuid/session/major/minor/comm and hex-encoded data.
- Flush path: `tty_audit_push()` checks `AUDIT_TTY_ENABLE`, locks current buffer, and pushes buffered bytes.
- Input accumulation: `tty_audit_add_data()` filters out PTY masters and optionally password-like canonical no-echo input unless `AUDIT_TTY_LOG_PASSWD` is set; it rotates buffers when device or canonicality changes or when full.
- Injection logging: `tty_audit_tiocsti()` records single-byte `TIOCSTI`.

Dependencies:
- Linux audit subsystem (`audit_log_*`, `audit_enabled`, loginuid/session helpers).
- TTY driver metadata to synthesize `dev_t`.
- Current task’s shared `signal_struct` for per-process audit state/buffer pointer.

Integration role:
- Sits on the TTY receive path as an optional side channel for security/audit observability.
- Couples process lifetime events (`fork`, `exit`) with buffered input capture.

Risks:
- State is attached to `current->signal`, so multi-threaded tasks share a single audit buffer and mutex; ordering is serialized but interleaving is possible.
- `tty_audit_exit()` swaps buffer pointer to `ERR_PTR(-ESRCH)` as a tombstone; callers must handle `ERR_PTR` carefully, which this file does.
- Logging policy intentionally skips PTY masters and hidden canonical password input in some modes; audit completeness depends on flags.

Study notes:
- The buffer pointer lifecycle (`NULL` -> allocated pointer -> `ERR_PTR(-ESRCH)`) is the core concurrency pattern here.
- `tty_audit_add_data()` is mostly about policy gating before it ever touches memory allocation.
