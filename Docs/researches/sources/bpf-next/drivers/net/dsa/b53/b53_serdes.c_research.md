# Research: sources/bpf-next/drivers/net/dsa/b53/b53_serdes.c

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/b53/b53_serdes.c`
- Purpose: SerDes/SGMII PCS support for Northstar Plus style B53 switch lanes.
- Important symbols: lane/block access helpers (`b53_serdes_*`), PCS ops `b53_pcs_ops`, exported helpers `b53_serdes_link_set()`, `b53_serdes_phylink_get_caps()`, `b53_serdes_phylink_mac_select_pcs()`, and `b53_serdes_init()`.
- Dependencies/integration: layered on top of common B53 register access and exposed to phylink through backend-provided `serdes_map_lane`/PCS selection hooks. Only backends that wire these hooks, notably SRAB, can use this logic.
- Risks/study notes: lane selection is cached in `dev->serdes_lane`; correctness assumes serialized register access via the core mutexed wrappers. Capability reporting is lane-specific, with lane 0 advertising 2500Base-X while lane 1 is limited to 1000Base-X/SGMII.
