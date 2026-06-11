# Research: sources/bpf-next/net/bridge/br_netlink.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_netlink.c`
- Purpose: main `AF_BRIDGE` rtnetlink control plane for bridge devices and bridge ports. It sizes, serializes, validates, applies, and notifies link/port/VLAN/MST/MRP/CFM state, and also exposes bridge link xstats.
- Important symbols/config: `br_fill_ifinfo()`, `br_setlink()`, `br_dellink()`, `br_getlink()`, `br_afspec()`, `br_setport()`, `br_fill_info()`, `br_fill_linkxstats()`, `br_port_policy`, `br_policy`, `br_link_ops`, `br_af_ops`. Feature gates materially change behavior: `CONFIG_BRIDGE_VLAN_FILTERING`, `CONFIG_BRIDGE_IGMP_SNOOPING`, `CONFIG_BRIDGE_NETFILTER`, `CONFIG_BRIDGE_CFM`, `CONFIG_BRIDGE_MRP`.
- Dependencies/integration/risk notes: tightly coupled to `br_private*.h` helpers plus `br_vlan_*`, `br_mst_*`, `br_mrp_*`, `br_cfm_*`, `br_switchdev_set_port_flag()`, and rtnetlink registration. Size/accounting bugs in `br_nlmsg_size()` and nested attribute builders are treated as kernel bugs (`WARN_ON(err == -EMSGSIZE)`), and the file mixes RTNL, bridge spinlocks, and RCU in ways that are easy to break if attribute flow or notification timing changes.
