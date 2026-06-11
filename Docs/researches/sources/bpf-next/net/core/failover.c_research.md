# Research: sources/bpf-next/net/core/failover.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/failover.c`
- Purpose: generic failover infrastructure that pairs a failover master device with matching slave devices sharing the same permanent MAC, aimed at accelerated datapaths and VF live migration.
- Core objects: global `failover_list` protected by `failover_lock`; each registered `struct failover` stores `ops` and the master `failover_dev`.
- Registration flow: `failover_register()` validates Ethernet type and ops, marks the device with `IFF_FAILOVER`, holds a netdev reference, adds it to the global list, logs registration, and scans existing netdevices in the namespace to attach matching slaves.
- Slave lifecycle: on netdevice notifier events, `failover_slave_register()` finds a matching master by `perm_addr`, registers an RX handler, links the slave as an active-backup upper, sets `IFF_FAILOVER_SLAVE | IFF_NO_ADDRCONF`, and calls optional failover ops. Unregister/link-change/name-change paths mirror that through callbacks.
- Integration role: sits between generic netdevice notifier events and subsystem-specific failover ops supplied by the registering failover driver or module.
- Dependencies: RTNL serialization, netdev upper/lower linkage, RX handler API, MAC matching via `ether_addr_equal`, and `struct failover_ops` callbacks from `<net/failover.h>`.
- Risks/study notes: matching is solely by permanent MAC. In environments with duplicate MACs inside a namespace, pairing would be ambiguous. The code assumes notifier callbacks run under RTNL and uses plain spinlock protection only for the global failover list.
