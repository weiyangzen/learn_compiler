# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_txrx.h

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_txrx.h`
- Purpose: public kTLS TX/RX interface for the mlx5e datapath, with feature-gated stubs when `CONFIG_MLX5_EN_TLS` is off.
- Important symbols:
  - `struct mlx5e_accel_tx_tls_state { u32 tls_tisn; }`: minimal TX-side per-packet state propagated into normal WQE build.
  - TX/RX hook declarations: `mlx5e_ktls_handle_tx_skb()`, `mlx5e_ktls_handle_rx_skb()`.
  - Completion/resync helpers: `mlx5e_ktls_handle_ctx_completion()`, `mlx5e_ktls_handle_get_psv_completion()`, `mlx5e_ktls_tx_handle_resync_dump_comp()`.
  - Inline helpers:
    - `mlx5e_ktls_tx_try_handle_resync_dump_comp()`: recognizes DUMP completions via `wi->resync_dump_frag_page`.
    - `mlx5e_ktls_handle_tx_wqe()`: writes `tis_tir_num` into a packet WQE control segment.
- Dependencies:
  - `en.h`, `en/txrx.h`, Linux TLS headers.
  - Queue/CQE/WQE info structs from the mlx5e datapath.
- Integration role: this is the glue header consumed by generic TX/RX code paths so they can optionally hand control to TLS offload logic without pervasive `#ifdef`s.
- Risks:
  - Stub behavior is intentionally silent when TLS is disabled; callers must not assume hooks did anything unless config/capability checks succeeded elsewhere.
- Study notes:
  - The header exposes only the minimum fast-path contract; most state lives privately in `ktls_tx.c`/RX code.
