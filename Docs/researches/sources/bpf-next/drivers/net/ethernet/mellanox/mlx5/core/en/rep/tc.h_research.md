# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.h`
- Public representor TC interface with `CONFIG_MLX5_CLS_ACT` gating. Exposes lifecycle hooks, netdevice event registration, flow update/encap attach APIs, TC setup, and the RX receive hook.
- In the disabled case it degrades cleanly to no-ops or generic GRO receive, which keeps non-offload builds simple while preserving call-site structure.
