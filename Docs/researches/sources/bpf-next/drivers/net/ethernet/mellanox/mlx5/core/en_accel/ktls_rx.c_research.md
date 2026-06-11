# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_rx.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_rx.c`
- Purpose: mlx5e kTLS RX offload implementation, including socket-to-flow-rule installation, TIR creation, hardware parameter WQEs, and asynchronous resync handling.
- Important symbols: `mlx5e_ktls_add_rx()/del_rx()` manage per-socket RX offload context; `post_static_params()` and `post_progress_params()` emit ICOSQ WQEs; `mlx5e_ktls_handle_rx_skb()` interprets TLS CQE status; resync machinery centers on `mlx5e_ktls_rx_resync_ctx` and `mlx5e_ktls_handle_get_psv_completion()`.
- Dependencies: TLS offload core, DEK/TIR helpers, `fs_tcp` per-socket rules, ICOSQ control-WQE layout, workqueues, socket lookup helpers, and NAPI-triggered resync flow.
- Integration role: this is the operational RX datapath/control-plane implementation for hardware TLS receive offload.
- Risks: concurrency is dense: refcounted per-socket contexts, deletion flags, work cancellation, delayed free until GET_PSV completion, list ownership under multiple locks, and async resync request lifecycle. Queue-full cases intentionally skip or retry resync work.
- Study notes: resync has two paths: packet-driven request start on CQE resync indication, then driver-issued GET_PSV to read hardware progress and end/cancel the async resync request; rule installation is deferred until TLS static/progress params complete.
