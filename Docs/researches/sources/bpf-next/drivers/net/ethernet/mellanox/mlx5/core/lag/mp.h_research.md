# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mp.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mp.h`
- Purpose: public interface for multipath LAG support and its per-LAG state container.
- Key symbols: `enum mlx5_lag_port_affinity` encodes normal / port1 / port2 pinning; `struct lag_mp` holds the FIB notifier, tracked route tuple (`mfi`, `priority`, `dst`, `dst_len`), and a workqueue.
- Dependencies/integration/risks: feature is compiled only with `CONFIG_MLX5_ESWITCH`; otherwise all helpers become no-ops or `false`, so callers must tolerate silent feature absence.
