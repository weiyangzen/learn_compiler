# Research: sources/bpf-next/drivers/net/ipvlan/ipvlan_main.c

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/ipvlan/ipvlan_main.c`
- Purpose: module lifecycle and netdevice control plane for ipvlan links: create/destroy ports, register rtnl link ops, manage addresses, device notifiers, ethtool/netdev ops, and mode/flag changes.
- Important symbols: `ipvlan_link_new()` / `ipvlan_link_delete()` construct and tear down slave devices; `ipvlan_init()` / `ipvlan_uninit()` manage shared `ipvl_port`; `ipvlan_open()` / `ipvlan_stop()` add/remove address hashes; `ipvlan_set_port_mode()` coordinates `IFF_NOARP` and L3S registration; notifier handlers track link, MTU, feature, address, and unregister events.
- Dependencies/config: uses core datapath exports from `ipvlan_core.c`, L3S helpers from `ipvlan_l3s.c`, IPv4/IPv6 address notifiers, rtnetlink link registration, and per-CPU stats. IPv6 address handling is `CONFIG_IPV6`-guarded.
- Integration role: this is the public ipvlan driver registration layer (`MODULE_ALIAS_RTNL_LINK("ipvlan")`), exposing ndo/ethtool/rtnl behavior and maintaining port-wide state shared by all slaves on one physical device.
- Risks: rollback in `ipvlan_set_port_mode()` must preserve prior flags and L3S state; address uniqueness enforcement spans all slaves on a port and depends on correct notifier ordering and `addrs_lock`.
- Study notes: the file splits cleanly into four areas: port lifecycle, device ops, rtnl link ops, and notifier/address-management logic; `ipvlan_link_new()` is the best top-down entry.
