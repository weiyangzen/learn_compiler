# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_utils.h

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_utils.h`
- Purpose: shared kTLS helper declarations, WQE struct layouts, and fetch/size macros used by TX and RX code.
- Important symbols:
  - Progress/auth state enums for device TLS tracker programming.
  - `union mlx5e_crypto_info`: overlays generic TLS info with AES-GCM-128/256 layouts.
  - WQE wrapper structs:
    - `mlx5e_set_tls_static_params_wqe`
    - `mlx5e_set_tls_progress_params_wqe`
    - `mlx5e_get_tls_progress_params_wqe`
  - Size/fetch macros: `MLX5E_TLS_SET_STATIC_PARAMS_WQEBBS`, `MLX5E_TLS_FETCH_*`.
  - Lifecycle APIs: `mlx5e_ktls_add_tx/del_tx`, `mlx5e_ktls_add_rx/del_rx`, `mlx5e_ktls_rx_resync()`.
- Dependencies:
  - Linux TLS core types.
  - mlx5e core WQE fetch helpers and mlx5 hardware segment structs via `en.h`.
- Integration role: centralizes the driver’s ABI assumptions about TLS WQE sizes/layouts so fast-path code can reserve room and fetch typed WQEs safely.
- Risks:
  - `MLX5E_TLS_FETCH_DUMP_WQE()` depends on `struct mlx5e_dump_wqe`, which is defined in `ktls_tx.c`; inclusion order and visibility matter.
- Study notes:
  - The fetch macros encode concrete binary layout assumptions; these are the places to inspect first when studying HW/driver contract changes.
