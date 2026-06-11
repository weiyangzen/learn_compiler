# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/trx.c

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/trx.c`
- Purpose: transmit/receive descriptor handling plus RX PHY-status translation for RTL8723BE PCI traffic.
- Important symbols/config: `_rtl8723be_map_hwqueue_to_fwqueue`, `rtl8723be_rx_query_desc`, `rtl8723be_tx_fill_desc`, `rtl8723be_tx_fill_cmddesc`, `rtl8723be_set_desc`, `rtl8723be_get_desc`, `rtl8723be_is_tx_desc_closed`, `rtl8723be_tx_polling`. RX path decodes `rx_fwinfo_8723be`/`phy_status_rpt`; TX path programs rate, BW, aggregation, RTS/CTS, security type, DMA address, and optional early-mode metadata.
- Dependencies/integration: heavily depends on descriptor accessors in `trx.h`, register constants from `reg.h`, mac80211 headers/status structs, PCI DMA mapping, and rtlwifi helper APIs such as `rtl_process_phyinfo`, `rtl_set_tx_report`, `rtl_get_tcb_desc`.
- Risks/study notes: `rtl8723be_is_tx_desc_closed()` ignores its `index` parameter and instead inspects `ring->idx`, so callers expecting per-index checks should be reviewed. RX AMPDU parsing also sets both `isampdu` and `isfirst_ampdu` from `paggr`; the packed descriptor struct contains a separate `faggr` bit, so first-subframe fidelity is not used here.
