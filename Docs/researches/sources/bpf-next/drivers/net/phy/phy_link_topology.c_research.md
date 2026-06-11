# Research: sources/bpf-next/drivers/net/phy/phy_link_topology.c

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phy_link_topology.c`
- Purpose: maintain a per-netdevice registry of PHY devices that are directly or indirectly part of the link path.
- Important symbols/config: on-demand allocator `netdev_alloc_phy_link_topology`; mutators `phy_link_topo_add_phy` and `phy_link_topo_del_phy`; xarray `topo->phys`; stable `phy->phyindex` reuse.
- Dependencies: `struct net_device::link_topo`, xarray allocation helpers, upstream classification via `enum phy_upstream`, optional SFP parent tracking through `phy_on_sfp()`.
- Integration role: used by attach/SFP paths in `phy_device.c` to model upstream MAC PHYs and chained PHYs behind an SFP/module topology.
- Risks: no teardown helper is shown in this subset, so lifetime management is elsewhere; add-path behavior differs for upstream MAC vs upstream PHY and rejects unknown upstream types.
- Study notes: the preserved `phyindex` is the notable ABI-like property here, allowing a PHY to leave and later re-enter topology without index churn.
