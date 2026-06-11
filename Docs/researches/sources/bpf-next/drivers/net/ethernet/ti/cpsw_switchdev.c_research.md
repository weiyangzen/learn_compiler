# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_switchdev.c

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_switchdev.c`
- Switchdev bridge/VLAN/MDB/FDB offload layer for the new driver, translating bridge notifier events into ALE state changes and managing async FDB programming.
- Important symbols: `cpsw_port_attr_set`, `cpsw_port_vlan_add/del`, `cpsw_port_mdb_add/del`, `cpsw_switchdev_event_work`, and notifier registration helpers. It depends on `switchdev`, bridge flags/STP state enums, ALE operations, and `cpsw_port_dev_check()` from `cpsw_new.c`.
- Integration/risk notes: VLAN membership and PVID updates are programmed directly into ALE plus per-port VLAN registers; CPU-port vs front-panel behavior is inferred from `orig_dev`. FDB add/del is deferred to `system_long_wq`, with copied MAC data and `dev_hold()` to keep the netdev alive, so ordering and teardown interactions are important to audit.
