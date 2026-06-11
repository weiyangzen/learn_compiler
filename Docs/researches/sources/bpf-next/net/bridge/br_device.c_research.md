# Research: sources/bpf-next/net/bridge/br_device.c

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bridge/br_device.c`
- Purpose: bridge master netdevice implementation: transmit path, device init/open/stop, feature negotiation, MTU/MAC handling, slave operations, FDB/MDB ndo hooks, and forward-path filling.
- Transmit path: `br_dev_xmit()` is the bridge egress datapath for locally originated packets. It clears bridge skb control state, honors netfilter hook indirection (`nf_br_ops`), runs ingress VLAN admission, optionally performs ARP/ND proxy-suppress logic, then forwards via FDB lookup, multicast MDB logic, or flooding.
- Device lifecycle: `br_dev_init()` allocates FDB/MDB/VLAN/multicast state; `br_dev_uninit()` tears it down. `br_dev_open()` and `br_dev_stop()` start/stop queueing, STP, and multicast snooping participation.
- Important symbols: exported RCU pointer `nf_br_ops`; `br_netdev_ops` wires the bridge into generic netdevice operations; `br_dev_setup()` initializes feature bits, lock/list heads, timers, defaults, and optional CFM/MRP lists.
- Feature/path integration: `br_fix_features()` recomputes bridge features from port set; `br_fill_forward_path()` resolves bridge forwarding/vlan behavior for path offload consumers.
- Netpoll support: conditional helpers allocate a `netpoll` per bridge port when the master is configured for netpoll.
- Risks/study notes: `br_dev_xmit()` mixes L2 forwarding, multicast snooping, VLAN filtering, and neighbor suppression in one hot path; the order is intentional. `br_dev_setup()` is the best map of bridge object initialization state before reading the rest of the subsystem.
