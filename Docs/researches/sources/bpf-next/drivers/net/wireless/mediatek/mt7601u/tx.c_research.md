# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/tx.c

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/tx.c`
- Purpose: mac80211 TX entrypoint, TXWI construction, queue mapping, status cleanup, and EDCA configuration.
- Important symbols: `skb2q()` maps mac80211 AC queues into hardware queue order; `mt7601u_push_txwi()` builds per-packet firmware TX descriptors; `mt7601u_tx_pktid_enc/dec()` implement a workaround for unreliable retry reporting.
- Integration role: `mt7601u_tx()` prepares SKBs for DMA enqueue via `mt7601u_dma_enqueue_tx()`, while `mt7601u_tx_stat()` pulls completion/retry info from MAC status FIFO and hands it to generic mt76 helpers.
- Dependencies: relies on `mac.h` structures/helpers not shown (`mt76_mac_tx_rate_val`, `mt7601u_mac_fetch_tx_status`, `mt76_send_tx_status`), and on header-pad helpers in `util.c`.
- Risks: retry accounting is intentionally approximate; status-driver private storage holds original packet length as a cast pointer, so assumptions about width/lifetime matter; TX path depends on correct headroom/padding before DMA.
