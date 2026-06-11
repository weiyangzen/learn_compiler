# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/port_tun.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/port_tun.c`
- Purpose: manages port-level tunnel entropy-calculation settings for encapsulation reformat users, especially coordinating VXLAN-like enable cases and NVGRE disable cases.
- Key symbols: `struct mlx5_port_tun_entropy_flags`, `mlx5_init_port_tun_entropy`, `mlx5_tun_entropy_refcount_inc/dec`, internal setters/query helpers.
- Dependencies/integration: depends on `mlx5_query_ports_check` / `mlx5_set_ports_check` and reformat type constants such as `MLX5_REFORMAT_TYPE_L2_TO_VXLAN` and `MLX5_REFORMAT_TYPE_L2_TO_NVGRE`.
- Risks: global/port-scoped entropy settings are shared mutable firmware state; the refcount logic forbids disabling entropy for GRE if enabling entries exist, so callers must handle `-EOPNOTSUPP`; decrement only treats VXLAN and NVGRE explicitly, not `L2_TO_L3_TUNNEL`.
- Study notes: the module is a policy layer over firmware capabilities, not packet processing itself.
