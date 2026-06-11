# Research: sources/bpf-next/include/linux/netdevice.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netdevice.h`
Core Linux networking header defining the `net_device` object model, queueing/NAPI primitives, driver callback ABI, stats helpers, notifier/event enums, and many inline fast-path helpers used across the stack.

- Important symbols: `struct net_device`, `struct netdev_queue`, `struct napi_struct`, `struct net_device_ops`, `struct header_ops`, `enum netdev_priv_flags`, `enum netdev_cmd`, `struct packet_type`, `struct softnet_data`, plus helpers like `napi_schedule()`, `dev_queue_xmit()`, `netif_*queue*()`, `netdev_start_xmit()`, and per-CPU stats alloc/update macros.
- Configuration surface is extensive: many fields and helpers are conditional on `CONFIG_XPS`, `CONFIG_BQL`, `CONFIG_NETFILTER_{INGRESS,EGRESS}`, `CONFIG_NET_XGRESS`, `CONFIG_NETPOLL`, `CONFIG_RFS_ACCEL`, `CONFIG_FCOE`, `CONFIG_XFRM_OFFLOAD`, `CONFIG_MACSEC`, `CONFIG_DPLL`, `CONFIG_PAGE_POOL`, `CONFIG_NET_SHAPER`, etc. This means the ABI visible to in-tree code is compile-shape dependent.
- Dependencies: pulls in scheduler/qdisc, skbuff, neighbour, XDP/BPF, ethtool, netns, notifier, and architecture/cache primitives. `netdevice_xmit.h` is included for per-context xmit recursion state.
- Integration role: this is the central kernel contract between network drivers and the generic networking core. Drivers fill `net_device_ops`, manage queue/NAPI lifecycle via these helpers, expose capabilities through feature flags, and participate in notifiers, XDP, qdisc, GRO/GSO, and namespace movement through structures defined here.
- Risks: this header mixes hot-path layout, locking rules, and broad subsystem hooks in one place. Wrong use of state bits, queue stop/wake semantics, refcount helpers, or lock ordering (`rtnl_lock` vs `netdev->lock` vs tx locks) will cause hangs, missed wakeups, UAFs, or performance regressions. Many helpers rely on subtle memory barriers and RCU expectations.
- Study notes: focus first on `struct net_device` cacheline groups, `struct net_device_ops`, NAPI state machine, queue/BQL helpers, and refcount/notifier APIs. The big comment blocks document intended semantics better than the raw field list.
