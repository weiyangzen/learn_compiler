# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_switchdev.c

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_switchdev.c`
- Purpose: switchdev integration for bridge/STP/VLAN/MDB/FDB offload when the device runs in hardware switch mode.
- Important symbols: `prueth_switchdev_attr_set()` handles STP and bridge flags; `prueth_switchdev_event_work()` asynchronously processes FDB add/del events; VLAN/MDB helpers call into `icssg_vtbl_modify()`, `icssg_set_pvid()`, and `icssg_fdb_add_del()`.
- Dependencies: Linux switchdev notifier APIs, bridge flags, and core driver FDB/VLAN primitives; gated by `prueth_dev_check()` so it only applies to running ICSSG ports in switch mode.
- Integration role: translates Linux bridge/switchdev objects into firmware table updates. It also marks successfully added local FDB entries as offloaded with `SWITCHDEV_FDB_OFFLOADED`.
- Risks: FDB event worker only acts when the address equals `emac->mac_addr`, so it is narrowly scoped and may not cover broader bridge-learned FDB cases; notifier paths allocate/copy MAC addresses under `GFP_ATOMIC`, so failure leads to dropped notifications; bridge VLAN handling ignores VIDs above 255 by design.
- Study notes: CPU-port handling is explicit via `netif_is_bridge_master(orig_dev)`, mapping Linux bridge master state onto `PRUETH_PORT_HOST`.
