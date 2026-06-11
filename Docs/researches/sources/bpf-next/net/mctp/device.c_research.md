# Research: sources/bpf-next/net/mctp/device.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/device.c`
- Purpose: MCTP device registration/lifetime plus RTNL address management and AF_MCTP link attributes.
- Important symbols: `__mctp_dev_get`, `mctp_dev_put`, `mctp_rtm_{new,del}addr`, `mctp_register_netdev`, notifier-driven `mctp_register/mctp_unregister`.
- Dependencies: netdevice notifier chain, rtnetlink AF hooks, route/neigh helpers for local address and device cleanup.
- Integration role: attaches `struct mctp_dev` to eligible netdevices, manages per-device EID lists, and exposes netlink address notifications.
- Risks: address array replacement uses manual allocation/swap plus spinlock; readers must honor RCU/refcount contracts; only certain device types auto-register (`ARPHRD_MCTP`, loopback, none).
- Study notes: local EID addition also creates a local route via `mctp_route_add_local`; AF-specific link attrs expose `IFLA_MCTP_NET` and physical binding.
