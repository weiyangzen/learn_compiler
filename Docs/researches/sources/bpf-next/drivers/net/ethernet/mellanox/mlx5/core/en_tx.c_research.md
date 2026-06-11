# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_tx.c

Source group: `group-002563-54ee1025d11a`
Grouped report: `Docs/researches/groups/group-002563-54ee1025d11a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_tx.c`
- Purpose: fast-path TX datapath for Ethernet/IPOIB SQs. Builds WQEs, handles inline headers, checksum/TSO offload, DMA mapping, MPWQE aggregation, PTP timestamp metadata, and TX completion cleanup.
- Important symbols/configuration:
  - Header sizing/inlining: `mlx5e_calc_min_inline()`, `mlx5e_tx_get_gso_ihs()`, `mlx5e_sq_calc_wqe_attr()`.
  - DMA/WQE build: `mlx5e_txwqe_build_dsegs()`, `mlx5e_txwqe_build_eseg()`, `mlx5e_sq_xmit_wqe()`.
  - MPWQE path: `mlx5e_tx_skb_supports_mpwqe()`, session start/add/complete helpers, `mlx5e_sq_xmit_mpwqe()`.
  - Main transmit entry: `mlx5e_xmit()`.
  - Completion-side cleanup: `mlx5e_poll_tx_cq()` consumes CQEs, unmaps DMA, frees skbs, updates BQL.
- Dependencies:
  - Network stack SKB/GSO/VLAN helpers, DMA API, mlx5 WQE layout/types, acceleration modules (IPsec, PSP, TLS, MACsec, PTP metadata).
  - IPOIB-specific path under `CONFIG_MLX5_CORE_IPOIB`.
- Integration role:
  - Sits between ndo start_xmit and mlx5 SQ doorbells.
  - Encodes packets into device-native SEND/LSO/MPWQE descriptors and ties software queue accounting to CQ completion processing.
- Risks:
  - Performance-sensitive code intentionally uses `unsafe_memcpy`; correctness depends on earlier inline-size calculation.
  - TX error handling must keep DMA FIFO, skb FIFO, `pc/cc`, and WQE info synchronized; bugs here can leak mappings or corrupt completions.
  - MPWQE and PTP metadata introduce alternate bookkeeping paths that must remain consistent with normal WQE completion logic.
- Study notes:
  - Follow one non-GSO packet through `mlx5e_xmit()` first, then TSO, then MPWQE.
  - The trio `mlx5e_tx_attr`, `mlx5e_tx_wqe_attr`, `mlx5e_tx_wqe_info` is the core software model around the hardware descriptor format.
