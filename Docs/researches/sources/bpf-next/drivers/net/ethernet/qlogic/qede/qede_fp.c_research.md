# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_fp.c

Source group: `group-002624-a707cbb9c36a`
Grouped report: `Docs/researches/groups/group-002624-a707cbb9c36a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_fp.c`
- Purpose: fast-path dataplane for the `qede` driver, covering Rx buffer lifecycle, Tx descriptor/DMA handling, NAPI poll, GRO/TPA aggregation, XDP transmit/redirect, and per-packet feature decisions.
- Important symbols: `qede_alloc_rx_buffer()` fills the RX BD ring with page-backed DMA buffers; `qede_free_tx_pkt()` / `qede_free_failed_tx_pkt()` unwind Tx DMA state; `qede_start_xmit()` builds FW BDs for normal, checksum-offloaded, tunneled, VLAN-tagged, and TSO traffic; `qede_poll()` is the NAPI entry coordinating Tx completions, XDP completions, Rx processing, and interrupt re-enable.
- Rx path structure: `qede_rx_process_cqe()` consumes CQEs from `rx_comp_ring`, optionally runs `qede_rx_xdp()`, validates checksum flags, builds SKBs with `qede_rx_build_skb()` / `qede_rx_build_jumbo()`, records RSS/PTP metadata, and hands packets to GRO via `qede_skb_receive()`. Page reuse is central: `qede_reuse_page()`, `qede_realloc_rx_buffer()`, and `qede_recycle_rx_bd_ring()` trade copying for page recycling and fallback reuse on allocation failure.
- GRO/TPA handling: `qede_tpa_start()`, `qede_tpa_cont()`, and `qede_tpa_end()` manage firmware-assisted aggregation state in `rxq->tpa_info[]`; `qede_fill_frag_skb()` appends page frags into aggregate SKBs; `qede_gro_receive()` finalizes checksum state for IPv4/IPv6 TCP GRO before passing the skb upward.
- XDP integration: `qede_rx_xdp()` supports `XDP_PASS`, `XDP_TX`, `XDP_REDIRECT`, `XDP_DROP`, and `XDP_ABORTED`; `qede_xdp_xmit()` and `qede_xdp_transmit()` use a dedicated XDP Tx queue and explicit producer flushing; `qede_xdp_tx_int()` frees XDP-originated DMA mappings or page-backed redirected frames.
- Dependencies: heavily tied to Linux net/core (`sk_buff`, GRO, NAPI, XDP, VLAN helpers), DMA API, and QED firmware queue primitives like `qed_chain_*`, `internal_ram_wr()`, and status block consumers. It also depends on `qede_ptp_record_rx_ts()` / `qede_ptp_tx_ts()` for timestamp handling.
- Risks and study notes: correctness depends on careful DMA map/unmap symmetry, ring producer/consumer ordering, and memory barriers (`wmb()`, `rmb()`, `smp_mb()`). Error paths around partial Tx mapping, TPA start failure, and XDP replacement-buffer allocation are subtle and worth tracing first when studying bugs.
