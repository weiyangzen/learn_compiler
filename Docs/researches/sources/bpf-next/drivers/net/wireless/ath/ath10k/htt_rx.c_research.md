# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/htt_rx.c

Source group: `group-002723-387febb9334c`
Grouped report: `Docs/researches/groups/group-002723-387febb9334c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htt_rx.c`
Purpose: core HTT target-to-host receive path for ath10k. It owns RX ring lifecycle, HTT indication parsing, RX descriptor decoding, A-MSDU/A-MPDU reconstruction, crypto/PN handling, delivery into mac80211, and several non-RX HTT events such as TX completion, BA session events, tx-fetch flow-control, and peer TX stats.

Important symbols/configuration:
- Ring management: `ath10k_htt_rx_alloc()`, `ath10k_htt_rx_free()`, `ath10k_htt_rx_ring_refill()`, `__ath10k_htt_rx_ring_fill_n()`, `ath10k_htt_rx_ring_free()`.
- RX assembly pipeline: `ath10k_htt_rx_amsdu_pop()`, `ath10k_htt_rx_handle_amsdu()`, `ath10k_htt_rx_h_ppdu()`, `ath10k_htt_rx_h_mpdu()`, `ath10k_htt_rx_h_undecap*()`, `ath10k_htt_rx_h_enqueue()`.
- HL/in-order variants: `ath10k_htt_rx_proc_rx_ind_hl()`, `ath10k_htt_rx_proc_rx_frag_ind_hl()`, `ath10k_htt_rx_in_ord_ind()`, `ath10k_htt_rx_pop_paddr32_list()`, `ath10k_htt_rx_pop_paddr64_list()`.
- HTT dispatcher and poll path: `ath10k_htt_t2h_msg_handler()`, `ath10k_htt_txrx_compl_task()`, `ath10k_htt_rx_hl_indication()`.
- ABI-sensitive choices come from `hw->rx_desc_ops`, `hw_params.target_64bit`, `bus_param.dev_type`, RX ring fill constants, and numerous HTT/RX descriptor flag bits.

Dependencies/integration:
- Depends heavily on Linux networking primitives (`sk_buff`, DMA APIs, NAPI, hash tables, timers, kfifo) plus mac80211/cfg80211 metadata structures.
- Integrates with ath10k peer/vif lookup, WMI-installed key state, HTT RX descriptor abstraction, tracing/debug helpers, and TX-side flow control from `htt_tx.c`.
- Bridges firmware HTT events into mac80211 RX, BA session control, TX completion cleanup, and per-peer airtime/statistics updates.

Risks:
- Very stateful and pointer-arithmetic-heavy: many `skb_put/pull/trim/push` operations depend on exact RX descriptor and decap layout.
- Ring corruption is handled by setting `htt->rx_confused`, effectively halting normal RX until reset.
- Locking is subtle: `rx_ring.lock`, `data_lock`, timers, NAPI queues, and RCU all interact.
- Crypto/fragment replay checks are partial and cipher-specific; monitor/offload/in-order paths diverge substantially.
- Several comments explicitly note best-effort or imperfect behavior, such as PPDU rate attribution and incomplete descriptor/reporting assumptions.

Study notes:
- Read this as a staged pipeline: ring pop -> PPDU metadata -> MPDU error/decrypt handling -> undecap -> queue -> NAPI delivery.
- Separate low-latency ring RX from high-latency (`HL`) indication RX early; they share concepts but not the same buffer format.
- The `ath10k_htt_rx_h_*` helpers are the most important conceptual seam: they convert firmware descriptor state into mac80211-visible RX status and frame shape.
