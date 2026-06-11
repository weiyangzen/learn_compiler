# Research: sources/bpf-next/net/tipc/core.c

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/tipc/core.c`
- Purpose: module entry/exit and per-network-namespace lifecycle for the TIPC stack.
- Important symbols: `tipc_init_net`, `tipc_exit_net`, `tipc_init`, `tipc_exit`, and global tunables `tipc_net_id`, `sysctl_tipc_rmem`.
- Configuration/dependencies: per-net ops, optional crypto startup/shutdown under `CONFIG_TIPC_CRYPTO`, sysctl registration, socket layer, topsrv, bearer setup, and netlink startup.
- Integration role: orchestrates initialization order for namespace state (`tipc_net`), name table, broadcast link, loopback packet tap, sockets, topology server, bearer notifier, and netlink interfaces; teardown mirrors that order carefully.
- Risks: multiple subsystems have cross-dependencies, so unwind order matters; `tipc_exit_net` waits for outstanding workqueue count after stopping subsystems; module init registers both pernet devices and pernet subsys hooks. This file is the best high-level map of stack startup dependencies visible in the prompt.
