# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mac.c

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mac.c`
- Purpose: Main MT7925 datapath and recovery implementation: WTBL access, RX parsing, TXWI generation, TX status/free handling, reset/coredump work, and USB/SDIO framing helpers.
- Important symbols/deps: `mt7925_mac_fill_rx()` is the central RX parser, decoding RXD groups, decryption metadata, AMSDU state, header-translation cases, radiotap HE/EHT info, and QoS sequencing; `mt7925_mac_write_txwi()` plus the `_8023/_80211` helpers build hardware TX descriptors; `mt7925_mac_tx_free()`, `mt7925_mac_add_txs()`, and `mt7925_mac_sta_poll()` reconcile firmware TX completion with mac80211 airtime/rate accounting; reset/coredump handling lives in `mt7925_mac_reset_work()` and `mt7925_coredump_work()`.
- Integration/risk/study: This is the shared low-level MAC layer used by the core and by USB/SDIO frontends via exported helpers like `mt7925_queue_rx_skb()` and `mt7925_usb_sdio_tx_prepare_skb()`. Risk is concentrated in dense packet/TLV parsing, RCU-backed WCID/link lifetime, and subtle unwind paths such as the explicit host-only MLO rollback helper.
