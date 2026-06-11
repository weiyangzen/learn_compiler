# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp_rxtx.h

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp_rxtx.h`
- Purpose: PSP datapath header defining metadata bit layout, per-packet TX state, and feature-gated helper APIs.
- Important symbols:
  - Metadata macros:
    - `MLX5_PSP_METADATA_MARKER()`
    - `MLX5_PSP_METADATA_SYNDROME()`
    - `MLX5_PSP_METADATA_HANDLE()`
  - `struct mlx5e_accel_tx_psp_state`: trailer length, key id, SPI, inner protocol, version.
  - Inline helpers:
    - `mlx5e_psp_is_offload_state()`
    - `mlx5e_psp_is_offload()`
    - `mlx5e_psp_txwqe_build_eseg_csum()`: sets outer/inner checksum flags based on PSP state.
    - `mlx5e_psp_tx_ids_len()`
    - `mlx5e_psp_is_rx_flow()`
- Dependencies:
  - `CONFIG_MLX5_EN_PSP`, Linux PSP/XFRM headers, mlx5e TX/RX types.
- Integration role: consumed by the generic TX WQE builder and RX CQE classifier to decide whether PSP-specific metadata/checksum/trailer handling is needed.
- Risks:
  - Metadata field packing is a hard binary contract with `psp.c` flow steering and CQE consumers; bit-layout changes must stay synchronized.
- Study notes:
  - The checksum helper distinguishes “inner_ipproto present” from plain transport-mode handling, which matters for tunnel-over-transport PSP packets.
