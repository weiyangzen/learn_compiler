# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/indir_table.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/indir_table.h`
Purpose: public interface for indirect table support with `CONFIG_MLX5_CLS_ACT` stubs. It exposes init/destroy, get/put, “needed?” predicate, and decap-vport accessor; study note is that stub behavior deliberately returns `-EOPNOTSUPP` or `false`, so call sites can compile unconditionally.
