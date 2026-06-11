# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_tx.c

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_tx.c`
- Purpose: TX-side kTLS offload implementation for mlx5e. It allocates per-socket offload context/TIS objects, manages a recycling pool, posts TLS parameter WQEs, and handles out-of-order/resync dump traffic.
- Important symbols:
  - `struct mlx5e_ktls_offload_context_tx`: per-TX TLS state (`expected_seq`, `tisn`, `ctx_post_pending`, crypto info, DEK, stats).
  - `mlx5e_ktls_get_stop_room()`: computes SQ stop-room budget for worst-case TLS TX programming and resync dump WQEs.
  - Pool API: `mlx5e_tls_tx_pool_*`, `pool_pop()`, `pool_push()`, `create_work()`, `destroy_work()`.
  - Context attach/detach: `mlx5e_set_ktls_tx_priv_ctx()`, `mlx5e_get_ktls_tx_priv_ctx()`, `mlx5e_ktls_add_tx()`, `mlx5e_ktls_del_tx()`.
  - WQE posting: `post_static_params()`, `post_progress_params()`, `mlx5e_ktls_tx_post_param_wqes()`, `tx_post_resync_dump()`.
  - Resync path: `tx_sync_info_get()`, `mlx5e_ktls_tx_handle_ooo()`, `mlx5e_ktls_tx_handle_resync_dump_comp()`.
- Dependencies:
  - Linux TLS core (`tls_get_ctx`, `tls_offload_ctx_tx`, record tracking helpers).
  - mlx5 command/WQE APIs (`mlx5_core_create_tis`, async callbacks, DMA mapping, SQ/WQ helpers).
  - `ktls_txrx.h`/`ktls_utils.h` builders and WQE-size macros.
  - Crypto DEK pool via `mlx5_ktls_create_key()` / `mlx5_ktls_destroy_key()`.
- Integration role: sits on the TX fast path. `mlx5e_ktls_handle_tx_skb()` decides whether to post context/resync WQEs before the packet WQE and sets `state->tls_tisn` so the normal TX path can stamp the right TIS into the packet WQE.
- Risks:
  - Async cleanup is intentionally fire-and-forget in places (`mlx5e_tls_priv_tx_cleanup()` does not inspect destroy submission failure); failed command submission could leak context memory or TIS state.
  - Pool refill/free work depends on thresholds and background workqueue timing; empty-pool fallback becomes synchronous and can affect latency.
  - Resync logic is sensitive to TLS record lifetime and page ref accounting; the code comments call out dropped retransmits after record ACK as expected behavior.
  - Only AES-GCM-128/256 are handled; unsupported ciphers hard-fail.
- Study notes:
  - `ctx_post_pending` means “first packet after context install must program device TLS params”.
  - Resync uses DUMP WQEs to replay prior plaintext fragments up to the needed record boundary, then advances `expected_seq`.
  - Debugfs only exposes TX pool size, so pool behavior is otherwise visible mainly through SW stats.
