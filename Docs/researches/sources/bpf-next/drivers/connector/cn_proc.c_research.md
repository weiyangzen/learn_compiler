# Research: sources/bpf-next/drivers/connector/cn_proc.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/connector/cn_proc.c`
Implements the process-events connector publisher and userspace multicast control protocol. Important symbols are the per-CPU `local_event` sequence counter, `proc_event_num_listeners`, message construction helpers like `send_msg()`, event emitters such as `proc_fork_connector()`/`proc_exit_connector()`, the packet filter `cn_filter()`, and control handler `cn_proc_mcast_ctl()`; it depends on connector core APIs, task/cred/pid-namespace helpers, and `sk->sk_user_data` state. Integration role is a bridge from kernel lifecycle hooks into netlink connector messages keyed by `CN_IDX_PROC/CN_VAL_PROC`. Risks/study notes: only listeners in the initial user and pid namespaces are honored for control, per-socket state is manually allocated/freed through connector bind/release hooks, and message alignment is carefully hand-managed with `CN_PROC_MSG_SIZE` plus a 4-byte offset.
