# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_rx.c

Source group: `group-002562-412f2ee692cb`
Grouped report: `Docs/researches/groups/group-002562-412f2ee692cb_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_rx.c`
- Purpose: core RX datapath for mlx5 Ethernet queues. It turns CQEs into `sk_buff`s, manages RX WQEs/pages, handles CQE compression, XDP/AF_XDP, MPWQE striding RQ, SHAMPO HW GRO, checksum/LRO metadata, representor/trap/IPOIB special cases, and drives RX CQ polling.
- Important symbols/configuration:
  - `mlx5e_rx_handlers_nic`, plus conditional `mlx5e_rx_handlers_rep` and `mlx5i_rx_handlers`: profile-specific handler tables.
  - CQE decompression path: `mlx5e_read_*slot`, `mlx5e_decompress_*`, `mlx5e_rx_cq_process_*_cqe_comp`.
  - WQE/page lifecycle: `mlx5e_page_alloc_fragmented`, `mlx5e_page_release_fragmented`, `mlx5e_alloc_rx_wqe`, `mlx5e_post_rx_wqes`, `mlx5e_alloc_rx_mpwqe`, `mlx5e_post_rx_mpwqes`.
  - Packet builders: `mlx5e_skb_from_cqe_linear/nonlinear`, `mlx5e_skb_from_cqe_mpwrq_linear/nonlinear`, `mlx5e_skb_from_cqe_shampo`.
  - Completion/metadata: `mlx5e_build_rx_skb`, `mlx5e_handle_csum`, `mlx5e_lro_update_hdr`, `mlx5e_shampo_update_hdr`, `mlx5e_skb_set_hash`.
  - Queue setup: `mlx5e_rq_set_handlers`, `mlx5e_rq_set_trap_handlers`.
- Dependencies:
  - Linux networking core: `skb`, GRO/NAPI, checksum helpers, page-pool, VLAN, IPv4/IPv6/TCP/UDP.
  - mlx5-specific CQE/WQE helpers and queue types from `en.h`, `en/txrx.h`, XSK/XDP helpers, representor/TC, devlink trap reporting.
  - Optional accelerators via `CONFIG_*`: kTLS, IPsec, MACsec, PSP, eswitch representors, IPOIB.
- Integration role:
  - Main receive loop is `mlx5e_poll_rx_cq()` -> CQE decompression/dispatch -> per-RQ handler (`handle_rx_cqe`) -> skb construction -> `mlx5e_complete_rx_cqe()` -> GRO or special consumer.
  - Connects hardware CQ/WQ ownership rules to Linux packet delivery and offload metadata propagation.
  - `mlx5e_poll_ico_cq()` separately services internal control SQ completions for UMR/TLS support needed by MPWQE RX setup.
- Risks:
  - Ownership/accounting is subtle: `frag_page->frags`, `skip_release_bitmap`, `MLX5E_WQE_FRAG_SKIP_RELEASE`, and XDP/XSK fast paths must stay balanced or pages leak/double-free.
  - CQE compression state is split across polls (`cqd->left`, `last_cqe_title`); budget handling intentionally returns “busy” mid-session, so regressions here can corrupt CQ state.
  - MPWQE/SHAMPO paths mix header/data placement, page boundaries, and GRO aggregation; `flush`/`match` handling and `consumed_strides` gating are easy places for off-by-one bugs.
  - Checksum logic has multiple fallback modes (`COMPLETE`, `UNNECESSARY`, `NONE`) plus tail-padding fixups and tunnel handling; feature/state mismatches can silently mis-mark packets.
  - Doorbell ordering is explicit (`dma_wmb`, CQ DB updates, `wmb`); reordering changes could cause HW races or CQ overruns.
- Study notes:
  - Read in this order: `mlx5e_poll_rx_cq()` -> `mlx5e_rx_cq_process_*()` -> `mlx5e_handle_rx_cqe*()` -> `mlx5e_skb_from_cqe*()` -> `mlx5e_build_rx_skb()`.
  - Keep cyclic RQ and linked-list striding RQ separate mentally; most complexity comes from MPWQE/XDP/SHAMPO combinations.
  - Stats touched here map directly into RX software stats in `en_stats.{c,h}`.
