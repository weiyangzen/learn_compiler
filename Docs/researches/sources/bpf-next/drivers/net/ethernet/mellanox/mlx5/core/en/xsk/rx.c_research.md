# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/rx.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/rx.c`
- Purpose: AF_XDP RX datapath helpers for allocating UMEM-backed receive buffers and converting completed packets into either XDP-consumed frames or copied SKBs.
- Important symbols: `mlx5e_xsk_alloc_rx_mpwqe()` fills MPWQE UMR mappings for multiple XSK frames; `mlx5e_xsk_alloc_rx_wqes_batched()` and `mlx5e_xsk_alloc_rx_wqes()` populate cyclic RQ WQEs; `mlx5e_xsk_skb_from_cqe_*()` drive XDP-vs-SKB receive handling.
- Dependencies: XSK allocator APIs, mlx5 UMR WQEs/KSM/KLM/MTT formats, `mlx5e_xdp_handle()`, CQE parsing, DMA sync helpers, and `napi_alloc_skb()`.
- Integration role: this is the RX-side glue between AF_XDP UMEM memory and mlx5 receive queues for both striding MPWQE and regular linear/cyclic RQ modes.
- Risks: code relies on strict layout assumptions (`mlx5e_xdp_buff` aliasing `xdp_buff_xsk`, `log_num_frags == 0`, offsets expected to be zero); partial batch allocation fallback paths are subtle; skip-release bits/bitmaps must align with later completion/free code.
- Study notes: `XDP_PASS` always copies from UMEM into a fresh SKB here; zero-copy is used only for XDP actions, not for pass-to-stack delivery.
