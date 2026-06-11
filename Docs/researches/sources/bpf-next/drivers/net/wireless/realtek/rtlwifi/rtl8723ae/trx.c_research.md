# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/trx.c

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/trx.c`
Purpose: TX descriptor construction, RX descriptor parsing, PHY-status translation, DMA mapping, and queue polling for RTL8723AE PCI rings.

Important symbols/configuration:
- `_rtl8723e_map_hwqueue_to_fwqueue`: maps beacon/mgmt/control to firmware queue selectors, otherwise uses SKB priority.
- `_rtl8723e_query_rxphystatus` / `translate_rx_signal_stuff`: decode CCK/OFDM PHY status into RSSI, EVM, signal quality/strength, packet-to-self/BSSID matches.
- `rtl8723e_rx_query_desc`: parses RX descriptor fields into `rtl_stats` and `ieee80211_rx_status`, including decrypted/FCS/HT/BW metadata.
- `rtl8723e_tx_fill_desc`: builds normal TX descriptors, including rate, RTS/CTS, BW/subcarrier, AMPDU density, security type, DMA address, MACID/rate-id.
- `rtl8723e_tx_fill_cmddesc`: builds command/H2C transmit descriptors.
- `rtl8723e_set_desc`, `rtl8723e_get_desc`, `rtl8723e_is_tx_desc_closed`, `rtl8723e_tx_polling`: ring/descriptor helpers.

Dependencies:
- Shared descriptor accessor macros and data structures from rtlwifi core and local `trx.h`.
- Power-save state affects HW sequence enabling; LED header is included but not actively used here.

Integration role:
- This is the DMA-facing edge between mac80211 SKBs and hardware rings.
- Its RX PHY parsing feeds rtlwifi signal/statistics machinery.

Risks:
- Descriptor packing is hardware-format-sensitive; small bit mistakes can break TX/RX silently.
- DMA mapping failures only log and return; caller behavior must tolerate unsent packets.
- RX decrypted flag handling has special IEEE80211w correction logic, easy to regress.
- `rtl8723e_is_tx_desc_closed` ignores its `index` argument and checks `ring->idx`, which is worth verifying against caller expectations.

Study notes:
- For transmit flow, start at `rtl8723e_tx_fill_desc`.
- For receive flow, start at `rtl8723e_rx_query_desc`, then follow PHY-status translation.
