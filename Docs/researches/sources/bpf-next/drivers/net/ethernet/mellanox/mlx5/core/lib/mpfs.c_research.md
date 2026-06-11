# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/mpfs.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/mpfs.c`
- Purpose: manages the hardware MPFS L2 table, mapping MAC addresses to HW entries with software refcounting.
- Key symbols: `struct mlx5_mpfs`, `struct l2table_node`, `mlx5_mpfs_init/cleanup`, `mlx5_mpfs_add_mac`, `mlx5_mpfs_del_mac`, `mlx5_mpfs_enable/disable`, low-level `set_l2table_entry_cmd`/`del_l2table_entry_cmd`.
- Dependencies/integration: uses `MLX5_CMD_OP_SET_L2_TABLE_ENTRY` / `DELETE_L2_TABLE_ENTRY`, eswitch-manager capability checks, bitmap allocation, `lib/mpfs.h` hash helpers.
- Risks: enable path may partially program hardware before an error and leaves already-installed entries active; cleanup warns if hash still populated; disable ignores command failures when deleting entries.
- Study notes: behavior is “software hash + hardware table slot bitmap”; when disabled, MACs remain tracked in software and are pushed later by `mlx5_mpfs_enable()`.
