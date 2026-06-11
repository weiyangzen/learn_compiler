# Research: sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-switchdev.c

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-switchdev.c`
- Purpose: switchdev bridge/switch offload layer for CPSW switch mode. It handles STP state, bridge flags, VLAN/MDB programming, and FDB add/delete propagation into ALE.
- Important symbols/config:
  `am65_cpsw_port_attr_set()` handles switchdev attributes such as STP state and bridge flood flags.
  `am65_cpsw_port_obj_add()/obj_del()` map VLAN and MDB objects to ALE operations.
  FDB events are deferred through `struct am65_cpsw_switchdev_event_work` and `system_long_wq`, with actual ALE updates in `am65_cpsw_switchdev_event_work()`.
- Dependencies/integration:
  Depends on `am65_cpsw_port_dev_check()` from NUSS to limit offload to switch-mode ports.
  Uses `cpsw_ale_*` heavily; notifiers are registered/unregistered by the core driver.
- Risks:
  FDB add/delete is asynchronous and copies MAC addresses into separately allocated memory; leaks or lifetime mistakes would show up here.
  VLAN/PVID logic treats CPU port and external ports differently; bridge master versus port device handling is easy to get wrong.
- Study notes:
  Focus on how Linux bridge/switchdev objects are translated into ALE state. The split between blocking notifiers and deferred work explains why some operations happen under RTNL later.
