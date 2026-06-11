# Research: sources/bpf-next/net/core/scm.c

Source group: `group-004051-d8fbec717164`
Grouped report: `Docs/researches/groups/group-004051-d8fbec717164_research.md`

## `sources/bpf-next/net/core/scm.c`
Purpose: socket control-message (`SCM_*`) send/receive support, especially credential passing, file-descriptor passing, security labels, and pidfd delivery for Unix sockets.

Important symbols/configuration:
- Credential validation: `scm_check_creds()` only allows credentials the caller could legitimately assume.
- FD passing: `scm_fp_copy()`, `scm_detach_fds()`, `scm_fp_dup()`, `__scm_destroy()`.
- Send-side parser: `__scm_send()` handles `SCM_RIGHTS` and `SCM_CREDENTIALS`.
- Receive-side helpers: `put_cmsg()`, `put_cmsg_notrunc()`, timestamp helpers, `scm_recv()`, `scm_recv_unix()`.
- PID/pidfd flow: `scm_replace_pid()` stores sender pid state; `scm_pidfd_recv()` creates and installs a pidfd when `sk->sk_scm_pidfd` is enabled.
- Security integration under `CONFIG_SECURITY_NETWORK`: `scm_passec()` adds `SCM_SECURITY`.

Dependencies/integration:
- Depends on VFS file lifetime (`fget_raw`, `fput`, `get_file`), user credentials/namespaces, pidfs/pidfd, LSM secctx conversion, Unix socket helpers, compat cmsg paths, and `io_uring` rejection.
- `SCM_RIGHTS` is restricted here to `PF_UNIX` sockets via `sock->ops->family`.
- Works with `struct scm_cookie` as the cross-layer container passed between protocol code and generic SCM helpers.

Risks:
- FD passing is security-sensitive: reference leaks, truncation, and unauthorized credential spoofing are all guarded here.
- `scm_fp_copy()` rejects `io_uring` files explicitly; that is a hard policy choice worth remembering when debugging ancillary-data failures.
- `put_cmsg()` truncates by setting `MSG_CTRUNC` instead of failing in some cases; callers needing all-or-nothing behavior must use `put_cmsg_notrunc()`.
- `scm_detach_fds()` assumes userspace control buffers; kernel callers are warned off.
- Pidfd emission can allocate/install a new fd during receive, so failures can be due to fd-table pressure, not just socket logic.

Study notes:
- Separate send-time parsing from receive-time formatting; they are intentionally asymmetric.
- Watch `msg->msg_control_is_user` and `MSG_CMSG_COMPAT`; many branches exist only for ABI/layout handling.
- The lifetime model is “collect refs on send, transfer/install on receive, then destroy cookie state.”
