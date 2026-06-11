# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/trx.c

Source group: `group-002871-330fefea2817`
Grouped report: `Docs/researches/groups/group-002871-330fefea2817_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/trx.c`
- Purpose: TX/RX datapath logic for RTL8192EE, including descriptor programming, RX descriptor decode, PHY status translation, DMA ring accounting, and early mode support.
- Important symbols/configuration: `_rtl92ee_map_hwqueue_to_fwqueue()`, `rtl92ee_rx_query_desc()`, `rtl92ee_tx_fill_desc()`, `rtl92ee_tx_fill_cmddesc()`, descriptor-ring helpers (`rtl92ee_get_available_desc`, `rtl92ee_is_tx_desc_closed`, `rtl92ee_set_desc`, `rtl92ee_get_desc`).
- Dependencies: shared `rtlwifi` stats/mac80211 helpers, descriptor accessors from `trx.h`, register constants from `reg.h`/`def.h`, DMA API, and PCI ring state in `rtl_pci`.
- Integration role: translates mac80211 SKBs and received buffers into the chip’s on-wire/on-DMA descriptor format; this is the critical boundary between generic networking code and hardware queues.
- Risks: DMA mapping happens here but unmapping is elsewhere and must stay consistent; `rtl92ee_tx_polling()` is empty, so explicit polling requests are effectively ignored in this file; RX status fields like `is_ht`/`rx_is40mhzpacket` are consumed here but not populated visibly in this function, so correct behavior depends on prior filling not shown.
- Study notes: `_rtl92ee_query_rxphystatus()` contains the chip-specific RSSI/EVM math; `_rtl92ee_insert_emcontent()` documents how “early mode” aggregates length metadata into an 8-byte header.
