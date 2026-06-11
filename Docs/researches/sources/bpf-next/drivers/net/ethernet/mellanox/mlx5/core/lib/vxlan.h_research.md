# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/vxlan.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/vxlan.h`
- Purpose: API and capability helpers for VXLAN port management.
- Key symbols: `mlx5_vxlan_max_udp_ports`, `mlx5_vxlan_allowed`, config-gated create/destroy/add/del/lookup/reset prototypes.
- Dependencies/integration: uses `CONFIG_VXLAN` and `MLX5_CAP_ETH(max_vxlan_udp_ports)`.
- Risks: “allowed” means the pointer is not `ERR_PTR`/`NULL`; callers must still respect hardware max-port limits externally.
- Study notes: error-pointer contract from `mlx5_vxlan_create()` is central.
