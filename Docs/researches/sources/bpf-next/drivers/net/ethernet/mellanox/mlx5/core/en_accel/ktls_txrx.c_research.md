# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_txrx.c

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_txrx.c`
- Purpose: shared WQE builder code for kTLS TX/RX static/progress parameter programming.
- Important symbols:
  - `fill_static_params()`: copies salt and record sequence into device TLS static context and sets TLS 1.2 / AES-GCM metadata.
  - `mlx5e_ktls_build_static_params()`: emits UMR-based static-params WQE for TIS/TIR.
  - `fill_progress_params()` and `mlx5e_ktls_build_progress_params()`: emit progress-tracker WQE with next record TCP sequence and auth/tracker state.
- Dependencies:
  - `union mlx5e_crypto_info` from `ktls_utils.h`.
  - TLS cipher structs from `<net/tls.h>`.
  - mlx5 IFC field macros (`MLX5_SET`, `MLX5_ADDR_OF`) and opmods/constants.
- Integration role: this file is the ABI-facing serializer from Linux TLS state into mlx5 hardware TLS WQE layout; TX and RX code call these builders instead of open-coding device fields.
- Risks:
  - Hardcoded to TLS 1.2 AES-GCM; unsupported cipher types only warn and return, leaving caller responsible for handling incomplete programming.
  - Static parameter build mutates no state itself; caller must maintain record-number updates before invoking it.
- Study notes:
  - Direction selects TIS vs TIR opmods; the underlying WQE shapes are shared.
  - `resync_tcp_sn` is embedded in static params, while `next_record_tcp_sn` is carried by progress params.
