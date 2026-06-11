# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp.h

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp.h`
- Purpose: PSP feature-gated public header exposing stats/state structs and lifecycle hooks.
- Important symbols:
  - `struct mlx5e_psp_stats`: RX/TX and error counters consumed by stats reporting.
  - `struct mlx5e_psp`: top-level PSP state (`psp_dev`, caps, FS pointer, `tx_key_cnt`, `tx_drop`).
  - `mlx5_is_psp_device()`: capability probe requiring generic PSP support plus AES-GCM-128 encrypt/decrypt caps.
  - RX/TX flow-table init/cleanup hooks and device registration hooks.
- Dependencies:
  - `CONFIG_MLX5_EN_PSP`, `net/psp/types.h`, `en.h`.
- Integration role: central header shared by control-plane init code and datapath code to recognize PSP-capable devices and access common state.
- Risks:
  - Capability helper is strict and excludes partial-capability devices even if some operations might be usable.
- Study notes:
  - `tx_key_cnt`/`tx_drop` are the visible software accounting fields; most packet counters come from flow counters in `psp.c`.
