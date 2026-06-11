# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib_vlan.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib_vlan.c`
- Purpose: implements PKey child/sub-interface support for mlx5 IPoIB, including QPN-to-netdev hash table management and child-specific open/close/profile behavior.
- Important symbols: `struct mlx5i_pkey_qpn_ht`, `mlx5i_pkey_add_qpn/del_qpn/get_netdev`, child netdev ops, and `mlx5i_pkey_nic_profile`.
- Dependencies: hash table/list/spinlock primitives, parent-interface helpers from `ipoib.c`, and common mlx5e open/close/TIS/QP logic.
- Integration role: child interfaces share parent RX resources and QPN hash table but own their own underlay QP/TIS and channels. The parent-child link is maintained via `mlx5i_parent_get/put`.
- Risks: `mlx5i_pkey_del_qpn()` looks up without locking before taking `ht_lock`, so correctness assumes no concurrent deletion of the same node outside expected lifecycle/NAPI constraints. Child RX queue count must not be less than the parent’s `real_num_rx_queues`. Open/close unwinding differs from the parent because RX resources are shared.
- Study notes: the file’s two concerns are separate: a small QPN lookup table for packet demux and an alternate mlx5e profile for child interfaces.
