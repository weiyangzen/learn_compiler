# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/mpfs.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/mpfs.h`
- Purpose: internal definitions and helpers for MPFS MAC-hash bookkeeping.
- Key symbols: `struct l2addr_node`, hash sizing macros, `mlx5_mpfs_foreach`, `l2addr_hash_find/add/del`, config-gated init/cleanup/enable/disable declarations.
- Dependencies/integration: relies on `ether_addr_equal`, `ether_addr_copy`, hlist APIs, and `kzalloc_obj`.
- Risks: macros embed allocation and deletion behavior, so callers must understand ownership; hash key is only `addr[5]`, so collisions are expected and resolved by list traversal.
- Study notes: useful for understanding how MPFS software state stores MACs independent of HW slot assignment.
