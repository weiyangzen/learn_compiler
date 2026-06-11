# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_new.c

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_new.c`
- Newer CPSW front-end driver focused on switchdev-style operation: it creates one netdev per slave port, supports runtime switch-mode vs dual-MAC toggling via devlink, manages bridge offload state, and reuses common CPDMA/ALE/XDP/CPTS code from `cpsw_priv.c`.
- Important symbols/configuration: `cpsw_is_switch_en`, devlink params `switch_mode` and `ale_bypass`, `cpsw_probe_dt()` parsing `ethernet-ports` children and `ti,dual-emac-pvid`, `cpsw_create_ports`, `cpsw_ndo_open/stop`, `cpsw_netdevice_event`, and runtime mode transitions in `cpsw_dl_switch_mode_set`.
- Integration/risk notes: this file shifts semantics from “one switch netdev plus optional second EMAC” to “port netdevs backed by shared host DMA,” which is why `emac_port` numbering and ALE programming differ from `cpsw.c`. Runtime mode switching rewrites ALE/PVID/TX minimum packet assumptions in-place; it is RTNL-serialized, but still a high-regression area because bridge membership, VLAN state, and per-port QoS must remain coherent.
