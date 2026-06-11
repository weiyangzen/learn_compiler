# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_dmfs.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_dmfs.c`
- `Purpose:` DMFS backend for CT rule programming using the regular TC rule insertion path.
- `Key symbols:` `mlx5_ct_fs_dmfs_ct_rule_add()/del()/update()`, `dmfs_ops`.
- `Dependencies / integration:` Stores the returned `mlx5_flow_handle` plus `attr` so it can replace or delete rules later using `mlx5_tc_rule_insert/delete`.
- `Risks / study notes:` `init()`/`destroy()` are no-ops; all state is per-rule. Update is implemented as insert-new then delete-old, so failure leaves old rule intact.
