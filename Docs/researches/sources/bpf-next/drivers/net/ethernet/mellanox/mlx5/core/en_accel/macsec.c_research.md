# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/macsec.c

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/macsec.c`
- Purpose: MACsec offload control plane for mlx5e. It manages MACsec objects, encryption keys, flow-steering rules, ASO state for EPN/replay protection, per-device/per-SC/per-SA bookkeeping, and notifier-driven async EPN updates.
- Important symbols:
  - Core state:
    - `struct mlx5e_macsec`: top-level instance with device list, `sc_xarray`, ASO state, notifier, workqueue.
    - `struct mlx5e_macsec_device`: per-MACsec-netdev context with TX SAs and RX SC list.
    - `struct mlx5e_macsec_rx_sc` / `struct mlx5e_macsec_sa`: receive secure channel and secure association tracking.
  - Object lifecycle: `mlx5e_macsec_create_object()`, `mlx5e_macsec_destroy_object()`, `mlx5e_macsec_modify_obj()`.
  - SA/SC/SecY ops: `mlx5e_macsec_add_*`, `upd_*`, `del_*` wired into `macsec_offload_ops`.
  - ASO plumbing: `mlx5e_macsec_aso_init()`, `macsec_aso_query()`, `macsec_aso_set_arm_event()`.
  - Async object-change handling: `macsec_obj_change_event()`, `macsec_async_event()`, `macsec_epn_update()`.
- Dependencies:
  - Linux MACsec stack (`struct macsec_context`, `macsec_ops`, metadata dst, SecY/SA/SC structs).
  - mlx5 crypto/key APIs, ASO library, general-object command interface, flow steering (`mlx5_macsec_fs_*`), xarray, notifier infrastructure.
- Integration role:
  - Hooks into `netdev->macsec_ops`, so Linux MACsec control operations create/destroy mlx5 offload objects and steering rules.
  - RX datapath later uses `ft_metadata` and `sc_xarray` to recover the right `metadata_dst`.
- Risks:
  - Concurrency is nontrivial: device/SC/SA lists are mutex-protected for control plane but also traversed under RCU in datapath and notifier work.
  - Many update paths tear down and recreate steering rules; partial failures can leave active/inactive flags diverging from rule presence until the next operation.
  - EPN handling depends on async object-change events and subsequent ASO query/modify cycles; missed events would stale `epn_msb/overlap`.
  - `mlx5e_macsec_offload_handle_rx_skb()` dereferences `xa_load()` result without a null guard before `->rx_sc`.
- Study notes:
  - Extended packet number support is split between object fields (`epn_msb`, `overlap`) and ASO mode parameter/event arm state.
  - `sc_xarray` is the RX datapath lookup table keyed by flow-steering metadata id, not by SCI directly.
  - TX offload is rule-based by encoding SA identity into flow steering; RX offload additionally attaches `metadata_dst`.
