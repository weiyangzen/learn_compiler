# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib.h

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib.h`
- Purpose: shared declarations and struct layout for mlx5 IPoIB support.
- Important symbols: `struct mlx5i_priv` extends `rdma_netdev` with underlay QP/TIS, pkey/QKey, sub-interface bookkeeping, QPN hash table, and embedded `mlx5e_priv` storage. Also defines WQE layout `struct mlx5i_tx_wqe` and helper macro `MLX5I_SQ_FETCH_WQE`.
- Configuration/constants: IPoIB encapsulation lengths, `MLX5I_MAX_NUM_TC`, default hard-header composition.
- Dependencies: conditional on `CONFIG_MLX5_CORE_IPOIB`; includes public flow-steering headers and mlx5e definitions.
- Integration role: this is the contract between `ipoib.c`, `ipoib_vlan.c`, TX datapath code, and ethtool glue. The `mlx5i_epriv()` macro is the key bridge from RDMA netdev private memory to the embedded mlx5e private object.
- Risks: the flexible-array layout in `mlx5i_priv` assumes allocation packs `mlx5e_priv` immediately after the IPoIB header; any mismatch in `sizeof_priv` usage would break casting. Many helpers are only declared under config guard.
- Study notes: understand the private memory layout and the QPN-to-netdev mapping support before reading child-interface code.
