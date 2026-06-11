# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/tx.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/tx.c`
- Purpose: core mt76 TX scheduling and completion logic shared across transports, including pending queues, mac80211 TXQ integration, packet-id tracking, power-save release, token accounting, and testmode completion handling.
- Important symbols/integration: `mt76_tx`, `mt76_txq_schedule*`, `mt76_tx_status_skb_add/get/done`, `__mt76_tx_complete_skb`, `mt76_queue_tx_complete`, `mt76_token_consume/release`, `mt76_rx_token_consume/release`; it depends on `queue_ops`, driver callbacks, mac80211 TXQ APIs, WED, and RCU-protected WCID state. Risks/study notes: logic spans multiple locks (`status_lock`, queue locks, `token_lock`, `phy->tx_lock`), packet-id timeouts are used to recover missing TXS, and offchannel/pending scheduling has subtle list requeue conditions.
