# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_txrx.c

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_txrx.c`
- Purpose: main Ionic datapath implementation for Tx, Rx, NAPI servicing, DMA mapping/unmapping, page-pool buffer management, XDP, checksum offload, TSO, HW timestamping, and interrupt moderation feedback.
- Important symbols: doorbell helpers (`ionic_txq_poke_doorbell`, `ionic_rxq_poke_doorbell`), Rx builders (`ionic_rx_build_skb`, `ionic_rx_copybreak`, `ionic_run_xdp`, `ionic_rx_fill`), Tx mappers/cleaners (`ionic_tx_map_skb`, `ionic_tx_clean`, `ionic_tx_tso`, `ionic_tx`), CQ service functions, and entrypoints `ionic_start_xmit` / `ionic_xdp_xmit`.
- Dependencies: Linux skb/NAPI/page_pool/XDP/DMA APIs, driver queue/CQ abstractions, descriptor encoders like `encode_txq_desc_cmd`, interrupt crediting, and PHC timestamp conversion via `ionic_lif_phc_ktime`.
- Integration role: this is the runtime fast path. It consumes queue state configured elsewhere, updates per-queue stats consumed by `ionic_stats.c`, and exposes the ndo/XDP transmit entrypoints plus NAPI poll handlers declared in `ionic_txrx.h`.
- Risks: correctness depends on strict queue ownership and ring index invariants; DMA map/unmap paths are delicate across normal skb and XDP flows; `ionic_tx_descs_needed` may linearize a GSO skb in place; the visible XDP frag sync loop uses `buf_info->page_offset` for later frags, which is worth checking closely for multi-buffer XDP correctness.
- Study notes: small Rx packets use copybreak into a linear skb and immediately recycle the page; larger packets stay in page-pool-backed frags for GRO. TSO stores mapping ownership on the first descriptor only and relies on completion walking up to `comp_index` to reclaim everything.
