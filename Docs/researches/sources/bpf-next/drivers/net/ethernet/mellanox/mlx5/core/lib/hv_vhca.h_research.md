# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv_vhca.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv_vhca.h`
- Purpose: public VHCA-agent control API and control-block format.
- Key symbols: `enum mlx5_hv_vhca_agent_type`, `struct mlx5_hv_vhca_control_block`, lifecycle APIs for the VHCA container and agents, `mlx5_hv_vhca_agent_write()`, and opaque `priv` accessor.
- Dependencies/integration/risks: fully stubbed in non-Hyper-V builds; callers can compile against the API but must tolerate `NULL` objects and inert behavior.
