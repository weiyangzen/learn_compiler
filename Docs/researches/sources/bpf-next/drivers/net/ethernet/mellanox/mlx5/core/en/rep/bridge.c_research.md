# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bridge.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bridge.c`
- Integrates representors with Linux bridge/switchdev. It links/unlinks bridge ports (including peer/shared-FDB cases), handles bridge VLAN/MDB/attribute operations, processes FDB add/del events asynchronously via work items, and runs periodic `mlx5_esw_bridge_update()` maintenance on an ordered workqueue.
- Important helpers resolve representor/vport identity through LAG and lower-dev stacks, and distinguish local vs peer eswitch ownership. Dependencies include switchdev notifiers, eswitch bridge offload core (`esw/bridge.h`), RTNL, and shared-FDB LAG checks. Risks: many paths depend on precise notifier context and device topology, and asynchronous FDB work must retain copied MAC/dev references correctly.
