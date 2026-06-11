# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/xmit.c

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/xmit.c`
Purpose: TX/RX datapath glue for the newer `b43` driver: builds firmware TX headers/PLCP, decodes RX headers, normalizes RSSI, and converts firmware TX status into mac80211-visible status.  
Important symbols/configuration: `b43_tx_legacy_rate_phy_ctl[]` maps legacy rates to PHY control bits; `b43_generate_plcp_hdr()` encodes CCK/OFDM PLCP; `b43_generate_txhdr()` is the main TX header constructor and handles fallback rates, RTS/CTS, encryption IV/TKIP P1K, firmware header variants (`B43_FW_HDR_598/351/410`); `b43_rx()` parses RX metadata and computes `ieee80211_rx_status`.  
Dependencies/integration: tightly coupled to `xmit.h` layouts, `phy_common.h`, and DMA/PIO backends via `b43_dma_handle_txstatus()`, `b43_pio_handle_txstatus()`, suspend/resume helpers, plus mac80211 helpers for rate lookup, duration calculation, RTS/CTS generation, and RX delivery.  
Risks/study notes: many paths depend on firmware revision/header format and PHY type; several `FIXME`/`TODO` markers show incomplete MIMO/PHY1 handling; retry counts are intentionally rewritten in `info->control.rates[0].count`, so status consumers must understand this mutation; RX timestamp reconstruction assumes prompt processing within ~65 ms.
