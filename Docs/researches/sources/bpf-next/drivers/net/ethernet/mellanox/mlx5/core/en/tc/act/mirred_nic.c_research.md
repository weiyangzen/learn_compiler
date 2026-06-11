# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mirred_nic.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mirred_nic.c`
- `Purpose:` NIC-namespace redirect to another mlx5 netdev on the same hardware, used for hairpin-like forwarding.
- `Key symbols:` `tc_act_can_offload_mirred_nic()`, `tc_act_parse_mirred_nic()`, `mlx5e_tc_act_mirred_nic`.
- `Dependencies / integration:` Requires same `netdev_ops` and same HW device; sets `HAIRPIN` flow flag and stores `mirred_ifindex[0]`.
- `Risks / study notes:` Only `FLOW_ACTION_REDIRECT` is supported here, not generic mirroring.
