# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge.h`
Purpose: public bridge-offloads interface and top-level `mlx5_esw_bridge_offloads` state definition. It exposes bridge/vport/FDB/MDB/VLAN control entrypoints plus notifier/workqueue/global ingress table members; study note is that this header defines only the cross-file control plane, while concrete bridge/port/VLAN/FDB structs and index constants live in `bridge_priv.h`.
