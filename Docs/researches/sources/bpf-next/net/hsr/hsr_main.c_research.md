# Research: sources/bpf-next/net/hsr/hsr_main.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/hsr_main.c`
- Purpose: module entry/exit and netdevice notifier handling for HSR/PRP masters and slaves.
- Important symbols: `hsr_netdev_notify()`, `hsr_port_get_hsr()`, `hsr_get_version()`, module init/exit, and notifier block `hsr_nb`.
- Dependencies/integration: reacts to link/admin/address/MTU/unregister events, delegates to device/debugfs/netlink/frame-registry helpers, and exports `hsr_get_version()`.
- Risks/study notes: notifier path is where slave address changes propagate to the master and, for PRP, to slave B. Slave unregister can trigger automatic master teardown when no slaves remain. The module exit path calls `hsr_debugfs_remove_root()` even though root creation is not visible in this subset, so root lifecycle should be checked elsewhere.
