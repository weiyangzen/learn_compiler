# Research: sources/bpf-next/net/ethtool/phy.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/phy.c`
- Purpose: generic-netlink GET handler exposing PHY topology metadata for a selected PHY attached to a netdevice.
- Important symbols: `phy_prepare_data()` resolves the target PHY via `ethnl_req_get_phydev()`, looks up its topology node in `dev->link_topo->phys`, and duplicates strings for PHY name, driver name, and optional upstream/downstream SFP names. `phy_fill_reply()` emits PHY index, names, upstream type/index, and SFP names.
- Dependencies: PHY topology (`phy_link_topology`, `phy_device_node`), SFP naming helpers, and RTNL-held access to `dev->link_topo`.
- Integration role: read-only per-PHY/topology inspection endpoint layered on the ethnl per-PHY dump/get machinery.
- Risks: assumes `phydev->drv` is valid when duplicating `drv->name`; missing topology node or no PHY returns `-EOPNOTSUPP`. Memory ownership is manual via `kstrdup()` and cleanup hook.
- Study notes: complements `mse.c` and `plca.c`; all three are PHY-aware, but `phy.c` is about topology/identity rather than PHY stats or configuration.
