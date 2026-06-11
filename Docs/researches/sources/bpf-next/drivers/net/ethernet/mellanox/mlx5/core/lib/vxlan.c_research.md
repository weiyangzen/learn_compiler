# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/vxlan.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/vxlan.c`
- Purpose: tracks configured VXLAN UDP destination ports in hardware and software.
- Key symbols: `struct mlx5_vxlan`, `struct mlx5_vxlan_port`, `mlx5_vxlan_create/destroy`, `mlx5_vxlan_add_port`, `mlx5_vxlan_del_port`, `mlx5_vxlan_lookup_port`, `mlx5_vxlan_reset_to_default`.
- Dependencies/integration: uses mlx5 FW commands `ADD_VXLAN_UDP_DPORT` / `DELETE_VXLAN_UDP_DPORT`, PF and `tunnel_stateless_vxlan` capability gating, RCU hash table for port lookup.
- Risks: `mlx5_vxlan_add_port()` does not check for duplicates before programming hardware and inserting into the hash; duplicate callers may produce duplicate software entries or FW command failure depending on firmware behavior. `lookup_port()` returns `NULL` in a `bool` function when not allowed, which is harmless but sloppy.
- Study notes: default IANA port `4789` is always added on create and preserved by reset-to-default.
