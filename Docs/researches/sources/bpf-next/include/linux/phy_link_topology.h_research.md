# Research: sources/bpf-next/include/linux/phy_link_topology.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy_link_topology.h`
- Purpose: models a netdevice’s PHY topology when multiple PHYs can participate in a single link path.
- Important symbols/config: `struct phy_link_topology`, `struct phy_device_node`, `phy_link_topo_add_phy()`, `phy_link_topo_del_phy()`, `phy_link_topo_get_phy()`.
- Dependencies/integration: used with netdevices, PHYLIB, SFP, and ethtool-facing upstream descriptions (`enum phy_upstream`).
- Risks/study notes: indexing is xarray-backed and uses `next_phy_index`; topology lookups return PHY instances by stable index for userspace-facing enumeration.
