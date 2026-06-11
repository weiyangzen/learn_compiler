# Research: sources/bpf-next/drivers/infiniband/core/roce_gid_mgmt.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/roce_gid_mgmt.c`
Purpose: manages RoCE GID cache population/removal in response to netdevice and IP address events, including bonding and VLAN/upper-device cases.

- Important symbols: `roce_gid_type_mask_support()`, `rdma_roce_rescan_device()`, `rdma_roce_rescan_port()`, `roce_del_all_netdev_gids()`, notifier handlers `netdevice_event()`, `inetaddr_event()`, `inet6addr_event()`, and init/cleanup entry points `roce_gid_mgmt_init()` / `roce_gid_mgmt_cleanup()`.
- Data/flow: converts IPv4/IPv6 addresses to `union ib_gid`, tags them with `ib_gid_attr.ndev`, then adds/removes all supported RoCE GID types per port. Work is deferred to ordered workqueue `gid-cache-wq` to avoid doing global enumeration directly in notifier context.
- Dependencies: `ib_cache_gid_*` helpers, `ib_enum_roce_netdev()` / `ib_enum_all_roce_netdevs()`, Linux netdevice, bonding, VLAN, IPv4/IPv6 address APIs, and RDMA protocol capability helpers.
- Integration role: bridges network stack topology/address changes into RDMA GID tables, which are needed for address resolution and RoCE path formation.
- Risks: complex filter logic around bonding master/slave transitions and upper/lower device traversal; many `dev_hold`/`dev_put` pairs and deferred work items make lifetime handling delicate; race avoidance relies on RTNL/RCU/workqueue ordering.
- Study notes: understand the filter callbacks first (`is_eth_port_of_netdev_filter`, `is_ndev_for_default_gid_filter`, `upper_device_filter`); they define when a netdevice contributes default GIDs versus IP-derived GIDs.
