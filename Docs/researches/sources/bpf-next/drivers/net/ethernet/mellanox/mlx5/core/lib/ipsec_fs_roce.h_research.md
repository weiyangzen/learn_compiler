# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/ipsec_fs_roce.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/ipsec_fs_roce.h`
- Purpose: public RoCE/IPsec flow-steering API.
- Key symbols: RX/TX create/destroy, `mlx5_ipsec_fs_roce_ft_get()`, init/cleanup, and MPV-support probe.
- Dependencies/integration/risks: callers must pass a devcom pointer for MPV peer lookup and manage per-family RX lifetimes separately.
