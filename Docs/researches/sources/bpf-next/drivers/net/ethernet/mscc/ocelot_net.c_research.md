# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_net.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_net.c`
- Purpose: main Linux netdev/switchdev/devlink glue for Ocelot ports: netdevice ops, TC offload dispatch, bridge/LAG integration, VLAN/FDB handling, phylink setup, FDMA xmit selection, and port probe/release.
- Important symbols/config: `ocelot_devlink_ops` forwards SB operations to `ocelot_devlink.c`; `ocelot_port_netdev_ops` defines the per-port netdev behavior; `static_branch_unlikely(&ocelot_fdma_enabled)` selects FDMA TX; notifier blocks handle netdevice and switchdev events.
- Dependencies/integration: ties together nearly every subsystem in this subset: flower/police/MRP/PTP/FDMA/stats/devlink/phylink, plus bridge/LAG switchdev helpers and MAC table workqueue actions.
- Behavior: ingress TC flower and matchall are supported through block callbacks; bridge/LAG membership is mirrored into hardware and switchdev offload state; port probing allocates an Ethernet netdev, learns its MAC in hardware, initializes phylink and optionally FDMA NAPI, then registers the interface.
- Risks/study notes: `ocelot_setup_tc_cls_flower()` rejects all egress flower offload even though `ocelot_flower.c` contains ES0 parsing; `tc_cls_can_offload_and_chain0()` in block setup suggests the netdev path only admits chain 0 despite the richer chain model; `ocelot_port_xmit_fdma()` ignores the return value from `ocelot_fdma_inject_frame()` and always returns `NETDEV_TX_OK`, so busy/error feedback relies entirely on FDMA-internal queue stopping.
