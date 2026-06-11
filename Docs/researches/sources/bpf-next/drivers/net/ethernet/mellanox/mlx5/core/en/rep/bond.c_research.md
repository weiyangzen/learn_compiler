# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bond.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bond.c`
- Supports bonding of mlx5 representors in eswitch offloads mode. It tracks per-LAG metadata (`metadata_reg_c_0`) and slave membership, programs ingress metadata on enslave, tears down ingress/egress/rx-rule state on unslave, and reacts to active-slave changes by repointing egress ACL forwarding and rebuilding the active RX rule.
- Integration is via netdevice notifier events (`CHANGEUPPER`, `CHANGELOWERSTATE`) and eswitch ACL helpers. Risks: all core operations assume `rtnl_lock`, metadata objects are shared across slaves of the same `lag_dev`, and mixed vendor/non-representor lower devices are explicitly unsupported.
