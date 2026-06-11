# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/geneve.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/geneve.c`
- Purpose: manages a single firmware GENEVE TLV option object shared by users on one device.
- Key symbols: `struct mlx5_geneve` stores the currently programmed `opt_class`, `opt_type`, object ID, mutex, and refcount; `mlx5_geneve_tlv_option_add()` either reuses the existing object if class/type match or creates a new `GENEVE_TLV_OPT` general object; `mlx5_geneve_tlv_option_del()` decrements the refcount and destroys the firmware object when the last user leaves.
- Dependencies/integration/risks: only enabled for `CONFIG_MLX5_ESWITCH`; supports exactly one active class/type tuple, so concurrent users needing different TLVs get `-EOPNOTSUPP`. Length participates only at create time, so study the reuse semantics if callers might vary it.
