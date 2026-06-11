# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/smfs.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/smfs.c`
- Purpose: thin wrappers around software-managed flow steering (`mlx5dr`) objects to bridge classic flow-spec structures into direct rule APIs.
- Key symbols: `mlx5_smfs_matcher_create/destroy`, `mlx5_smfs_table_get_from_fs_ft`, `mlx5_smfs_action_create_dest_table`, `mlx5_smfs_action_create_flow_counter`, `mlx5_smfs_rule_create/destroy`.
- Dependencies/integration: depends entirely on `mlx5dr`/DR headers and uses `struct mlx5_flow_spec` match buffers as matcher masks and rule values.
- Risks: no extra validation; callers must provide properly initialized `mlx5_flow_spec` and action arrays.
- Study notes: this file is adapter glue, not policy.
