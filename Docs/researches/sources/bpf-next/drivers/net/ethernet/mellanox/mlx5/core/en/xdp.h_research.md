# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xdp.h

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xdp.h`
- Purpose: shared XDP/AF_XDP transmit-side declarations and hot-path helpers for mlx5e; defines how XDP frames are tracked, queued, inlined, and doorbelled.
- Important symbols: `enum mlx5e_xdp_xmit_mode` distinguishes completion cleanup paths (`FRAME`, `PAGE`, `XSK`); `union mlx5e_xdp_info` is the FIFO payload for completion bookkeeping; inline thresholds are set by `MLX5E_XDP_MIN_INLINE`, `MLX5E_XDP_INLINE_WQE_MAX_DS_CNT`, and `MLX5E_XDP_INLINE_WQE_SZ_THRSD`.
- Dispatch/config: `INDIRECT_CALLABLE_DECLARE(...)` exposes two transmit/check implementations, likely normal vs MPWQE, with `mlx5e_set_xmit_fp()` selecting them; `mlx5e_xdp_tx_enable/disable()` toggle `MLX5E_STATE_XDP_TX_ENABLED` and `MLX5E_STATE_XDP_ACTIVE`.
- Dependencies: Linux XDP/XSK APIs, mlx5 queue types from `en.h` and `en/txrx.h`, DMA/page metadata, and device notify path `mlx5e_notify_hw()`.
- Integration role: central contract used by normal XDP, AF_XDP TX, and completion polling code; helpers like `mlx5e_xdp_mpwqe_add_dseg()` and FIFO push/pop are small but critical building blocks used by `.c` datapath files.
- Risks/study notes: several helpers rely on queue invariants and exact layout assumptions; `mlx5e_xdp_mpwqe_add_dseg()` mixes inline copy and DMA segments based on runtime load; `mlx5e_xdp_get_inline_state()` uses fixed watermarks, so behavior under heavy backlog is policy encoded in the header, not runtime-configured.
