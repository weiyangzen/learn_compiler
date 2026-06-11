# Research: sources/bpf-next/include/linux/phy_port.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy_port.h`
- Purpose: abstraction for a physical port exposed by a PHY, including media-dependent and MII-facing ports.
- Important symbols/config: `struct phy_port`, `struct phy_port_ops`, helpers like `phy_port_alloc()`, `phy_of_parse_port()`, `phy_port_update_supported()`, `phy_port_restrict_mediums()`, and predicates `phy_port_is_copper()/is_fiber()`.
- Dependencies/integration: depends on ethtool link mode masks and PHYLIB; intended for multi-port or media-flexible PHYs.
- Risks/study notes: the model distinguishes `is_mii` versus MDI and allows generic DT-described ports to be overridden by driver logic via `not_described`; that split is important for attach callbacks in `struct phy_driver`.
