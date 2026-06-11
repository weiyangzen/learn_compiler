# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/htt_tx.c

Source group: `group-002723-387febb9334c`
Grouped report: `Docs/researches/groups/group-002723-387febb9334c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/htt_tx.c`
Purpose: HTT host-to-target transmit control and data path. It allocates TX-side shared memory, manages pending MSDU IDs and TX queue state, builds HTT TX descriptors/commands, submits frames over HTC/HIF, and sends setup/configuration commands for RX ring, aggregation, fragment descriptor banks, and tx-fetch responses.

Important symbols/configuration:
- TX queue depth/flow control: `ath10k_htt_tx_txq_calc_size()`, `__ath10k_htt_tx_txq_recalc()`, `__ath10k_htt_tx_txq_sync()`, `ath10k_htt_tx_txq_update()`.
- Pending accounting: `ath10k_htt_tx_inc_pending()`, `ath10k_htt_tx_dec_pending()`, `ath10k_htt_tx_mgmt_inc_pending()`, `ath10k_htt_tx_mgmt_dec_pending()`, `ath10k_htt_tx_alloc_msdu_id()`.
- Memory setup: continuous TX buffers and fragment descriptors in 32/64-bit variants, plus optional `tx_q_state` DMA area and `txdone_fifo`.
- Frame submission: `ath10k_htt_mgmt_tx()`, `ath10k_htt_tx_hl()`, `ath10k_htt_tx_32()`, `ath10k_htt_tx_64()`.
- HTT control messages: version/stats requests, RX ring config, fragment bank config, aggregation config, and `ath10k_htt_tx_fetch_resp()`.

Dependencies/integration:
- Depends on HTC/HIF transport, DMA mapping, `idr`, `kfifo`, mac80211 TXQ APIs, and ath10k skb control metadata.
- Shares ABI with `htt_rx.c`: RX side consumes TX completions, tx-fetch indications, and mode-switch updates for peer flow control.
- Behavior is driven by `hw_params.target_64bit`, `continuous_frag_desc`, `disable_tx_comp`, firmware peer-flow-control feature bits, and TX mode (`RAW`, `NATIVE_WIFI`, `ETHERNET`, `MGMT`).

Risks:
- Descriptor construction is transport- and width-specific; 32-bit, 64-bit, and HL paths are distinct and easy to desynchronize.
- Error handling must unwind DMA mappings and MSDU IDs correctly; leaks or double-frees would be costly.
- Uses manual MIC tail extension for some protected management/raw frames, so payload length assumptions matter.
- The low-latency path bypasses normal HTC framing for TX data via scatter-gather HIF submission; that improves performance but raises coupling to firmware ABI and DMA layout.
- Queue depth encoding saturates into compact HTT state fields; peer-flow-control correctness depends on matching firmware interpretation.

Study notes:
- Treat this as two layers: resource management/allocation, then per-packet descriptor emission.
- The ops tables at the end are the best map of platform split: 32-bit LL, 64-bit LL, and HL choose different builders and setup messages.
- RX ring setup lives here because it is an HTT H2T control command, even though the runtime ring logic is in `htt_rx.c`.
