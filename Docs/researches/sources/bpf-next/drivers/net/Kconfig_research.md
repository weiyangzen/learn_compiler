# Research: sources/bpf-next/drivers/net/Kconfig

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/Kconfig`
- **Purpose:** Top-level network device configuration menu covering net core features, virtual/tunnel devices, bus/class submenus, Xen/VMware/Hyper-V, and test devices.
- **Important configuration:** `NETDEVICES` gates the subtree; `NET_CORE` gates core virtual/tunnel drivers; this file introduces many individual netdev options such as `WIREGUARD`, `OVPN`, `AMT`, `TUN`, `VETH`, `NETKIT`, `NETDEVSIM`, `NET_FAILOVER`.
- **Dependencies/integration:** Pulls in many subordinate Kconfig files via `source`, and defines selected helper symbols (`NETPOLL`, `NET_POLL_CONTROLLER`, `IPVLAN_L3S`, etc.). `AMT` is the visible enable for `drivers/net/amt.c`.
- **Risks:** Some options are tightly coupled to crypto, netfilter, or namespace/tunnel helpers through `select`; incorrect assumptions about implicit dependencies can break minimal configs.
- **Study notes:** `NETDEV_LEGACY_INIT` exists specifically for old ISA-style boot-time probing and is what builds `Space.c`.
