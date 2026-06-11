# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/txrx.c

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/txrx.c`
- Purpose: TX completion unref/status propagation and peer map/unmap bookkeeping for HTT-driven data path.
- Important symbols: `ath10k_txrx_tx_unref()`, peer lookup helpers `ath10k_peer_find()` / `ath10k_peer_find_by_id()`, wait helpers for peer creation/deletion, and HTT event handlers `ath10k_peer_map_event()` / `ath10k_peer_unmap_event()`.
- Dependencies: ath10k core/HTT/mac/debug, mac80211 TX status APIs, DMA mapping APIs, IDR for pending TX lookup, and waitqueue/spinlock primitives.
- Integration role: on TX completion it releases HTT bookkeeping, updates mac80211 status/ACK metadata/airtime, handles off-channel completion, and returns SKBs to the stack. Peer map handling tracks firmware peer IDs to software peer objects for later RX/TX operations.
- Risks/study notes: the TX completion path is synchronization-heavy and easy to get wrong: pending IDR removal under `htt->tx_lock`, data-lock protected offchannel completion, RCU usage for STA access, and different behavior for HL vs non-HL bus types. Peer map consistency depends on correct event ordering from firmware.
