# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs.h`
- `Purpose:` Abstract interface for CT flow steering backends.
- `Key symbols:` `struct mlx5_ct_fs`, `struct mlx5_ct_fs_rule`, `struct mlx5_ct_fs_ops`, backend getters for DMFS/SMFS/HMFS.
- `Dependencies / integration:` CT code selects an ops implementation depending on steering mode and kernel config.
- `Risks / study notes:` `priv_data[]` is a flexible payload sized by `ops->priv_size`; backend init code must match allocation discipline elsewhere.
