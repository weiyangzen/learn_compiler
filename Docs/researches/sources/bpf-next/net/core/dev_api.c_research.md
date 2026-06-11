# Research: sources/bpf-next/net/core/dev_api.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/dev_api.c`
- Purpose: thin exported wrappers around internal `netif_*` operations, adding the appropriate netdevice locking and a few sequencing guarantees for callers outside the deepest core.
- Important symbols: `dev_change_name`, `dev_set_alias`, `dev_change_flags`, `dev_set_group`, `dev_set_mac_address_user`, `dev_change_net_namespace`, `dev_change_carrier`, `dev_change_tx_queue_len`, `dev_change_proto_down`, `dev_open`, `dev_close`, `dev_eth_ioctl`, `dev_set_mtu`, `dev_disable_lro`, `dev_set_promiscuity`, `dev_set_allmulti`, `dev_set_mac_address`, `dev_xdp_propagate`, `netdev_state_change`, `dev_set_threaded`.
- Integration role: this is the stable call-in layer used by ioctl/netlink/user-facing paths. The wrappers standardize whether a path takes `netdev_lock_ops()` or `netdev_lock()`, and whether it must also force deferred RX-mode work via `netif_rx_mode_sync()`.
- Concurrency details: most functions serialize through `netdev_lock_ops()`. `dev_set_mac_address_user()` additionally takes `dev_addr_sem`. `dev_change_flags()`, `dev_set_promiscuity()`, and `dev_set_allmulti()` explicitly sync RX mode before releasing the ops lock.
- Dependencies: includes only `linux/netdevice.h`, `net/netdev_lock.h`, and internal `dev.h`, showing this file’s role as a minimal API shim over larger internals.
- Risks/study notes: behavior is mostly delegated, so bugs here are likely sequencing bugs. The explicit `netif_rx_mode_sync()` calls are notable because they make async driver RX filter updates appear synchronous to userspace-triggered state changes.
