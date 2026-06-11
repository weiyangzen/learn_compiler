# Research: sources/bpf-next/net/8021q/Kconfig

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/Kconfig`
- Purpose: build configuration for VLAN support and optional GVRP/MVRP helpers.
- Important symbols/config: `VLAN_8021Q`, `VLAN_8021Q_GVRP`, `VLAN_8021Q_MVRP`.
- Dependencies: `VLAN_8021Q_GVRP` selects `GARP`; `VLAN_8021Q_MVRP` selects `MRP`.
- Integration role: controls whether VLAN module includes control-plane propagation protocols in addition to basic 802.1Q/802.1ad device support.
- Risks: build-time only.
- Study notes: base option covers both 802.1Q and 802.1ad VLAN interfaces.
