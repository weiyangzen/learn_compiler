# Research: sources/bpf-next/kernel/audit.c

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/kernel/audit.c`
- Purpose: main kernel audit transport/control layer: netlink interface, auditd connection tracking, queueing/backpressure, record formatting buffers, feature/state changes, loginuid handling, and miscellaneous audit logging helpers.
- Important symbols/config: global state includes `audit_enabled`, `audit_failure`, rate/backlog limits, `auditd_conn`, three skb queues (`audit_queue`, `audit_retry_queue`, `audit_hold_queue`), and `kauditd_task`. Control paths include `audit_receive_msg()` for netlink commands, `auditd_set()/auditd_reset()` for daemon connection state, `audit_log_start()/audit_log_end()` for record assembly, and `audit_set_loginuid()`. Boot/setup hooks: `audit_init()` via `postcore_initcall`, `audit=` and `audit_backlog_limit=` via `__setup`.
- Dependencies: netlink, per-net namespace state, PID/user namespaces, LSM secctx APIs, tty/mm/path helpers, skbuff management, kernel threads, and many audit subsystem helpers declared in `audit.h`.
- Integration role: this is the audit subsystem hub. Other kernel code calls `audit_log*`, `audit_filter()`, `audit_signal_info()`, and task/session helpers; userspace talks to it through `NETLINK_AUDIT`.
- Risks: queue/backlog behavior is subtle: producers may block, drop, printk-fallback, or panic depending on config and context. Connection state is RCU-protected and reset on unicast errors; mishandling could leak net refs or lose records. Record formatting spans multiple skbs with shared timestamp/serial, so consumers depend on stable framing.
- Study notes: follow the hot path `audit_log_start()` -> append data -> `audit_log_end()` -> `kauditd_thread`. For control flow, `audit_receive()` serializes with `audit_ctl_lock()` to avoid reentrancy and owner self-deadlock.
