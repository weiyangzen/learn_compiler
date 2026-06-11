# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mcg.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mcg.c`
- Purpose: minimal wrappers to attach/detach QPs from multicast groups.
- Key symbols: `mlx5_core_attach_mcg`, `mlx5_core_detach_mcg`.
- Dependencies/integration: uses `attach_to_mcg` / `detach_from_mcg` FW commands and RDMA `union ib_gid`.
- Risks: no local validation beyond command formatting; callers own QPN/GID correctness.
- Study notes: simple command marshaling file.
