# Research: sources/bpf-next/net/sunrpc/sunrpc_syms.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/sunrpc_syms.c`
- **Purpose:** Module-level init/exit and exported per-network-namespace lifecycle for the SunRPC core.
- **Important symbols:** `sunrpc_net_id`, `sunrpc_init_net`, `sunrpc_exit_net`, `sunrpc_net_ops`, `init_sunrpc`, `cleanup_sunrpc`.
- **Initialization order:** Brings up mempools/workqueues first, then auth, cache infra, per-net subsystem, `rpc_pipefs`, sysfs/debugfs/sysctl, and finally socket transports. Exit reverses that order and ends with `rcu_barrier()`.
- **Dependencies/integration:** Orchestrates `rpc_proc_*`, auth caches, `rpc_pipefs_*`, sysfs/debugfs, client and server socket transports, and per-net `struct sunrpc_net` setup/teardown.
- **Risk points:** Ordering is critical because many subsystems hold per-net state or RCU callbacks. `WARN_ON_ONCE(!list_empty(&sn->all_clients))` shows teardown expects all clients to be gone before per-net exit completes.
- **Study notes:** This is the top-level map of the subsystem. If tracing startup/shutdown bugs, start here.
