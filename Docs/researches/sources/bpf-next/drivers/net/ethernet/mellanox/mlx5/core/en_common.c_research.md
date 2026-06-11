# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_common.c

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_common.c`
- Purpose: shared mlx5e “global resource” management for a device: PD, transport domain, mkey, BFREG doorbells, TIS arrays, and DEK private context.
- Important symbols:
  - `mlx5e_create_mkey()`: creates a PA-mode mkey with relaxed ordering when supported.
  - `mlx5e_create_tis()` / `mlx5e_destroy_tis()`: transport interface helpers with LAG affinity handling.
  - `mlx5e_create_mdev_resources()` / `mlx5e_destroy_mdev_resources()`: top-level resource allocation/teardown.
  - TIR refresh helpers: `mlx5e_modify_tirs_lb()`, `mlx5e_refresh_tirs()`.
- Dependencies:
  - Devlink generic param `num_doorbells`.
  - mlx5 core resource allocators, BFREG API, crypto DEK init/cleanup, TIR builder/modify API.
- Integration role: this file initializes the hardware objects that many higher layers depend on, including TLS/MACsec/PSP code that reuses PD/TD/mkey or DEK infrastructure.
- Risks:
  - Partial BFREG allocation is accepted; callers get fewer doorbells than requested and must tolerate `res->num_bfregs < requested`.
  - TIS allocation rollback is index-sensitive and easy to break if loop structure changes.
  - `mlx5e_refresh_tirs()` is skipped on devices with `tis_tir_td_order`; behavior differs by capability.
- Study notes:
  - `mdev->mlx5e_res` is the shared anchor for cross-netdev hardware state on the NIC.
  - This is the place to inspect when an accelerator feature needs PD/TD/mkey provenance.
