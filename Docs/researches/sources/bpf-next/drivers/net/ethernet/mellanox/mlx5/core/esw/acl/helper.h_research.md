# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/helper.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/helper.h`
Purpose: shared ACL helper declarations for eswitch ingress/egress code. Important symbols are `esw_acl_table_create()`, ingress/egress table/group/rule destroy helpers, and egress VLAN rule/group creators; dependency is `eswitch.h` types (`mlx5_eswitch`, `mlx5_vport`, flow objects). Integration role is narrow API surface between common ACL helpers and legacy/offload implementations; study note is to pair each prototype with its concrete user sites here because lifetime ownership is spread across `vport->ingress`/`vport->egress`.
