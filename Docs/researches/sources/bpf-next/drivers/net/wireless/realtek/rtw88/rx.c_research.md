# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rx.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rx.c`
- Purpose: common RX-side bookkeeping and RX descriptor interpretation.
- Important symbols: `rtw_rx_stats()` counts unicast data bytes/packets globally and per-vif; `rtw_rx_query_rx_desc()` parses `struct rtw_rx_desc` into `rtw_rx_pkt_stat`; `rtw_update_rx_freq_from_ie()` fixes scan-channel attribution from beacon/probe-response IEs.
- Dependencies: mac80211 header/status types, PHY-status callback via `rtwdev->chip->ops->query_phy_status`, firmware feature checks, and vif/station iteration helpers from `util.h`.
- Integration role: bridges raw hardware RX metadata into mac80211 `ieee80211_rx_status`, plus internal EWMA tracking for RSSI/SNR/EVM and per-station average RSSI.
- Risks: pointer arithmetic depends on descriptor size, driver-info size, and shift fields being trustworthy; invalid descriptor content can skew header parsing, though bad rates are clamped.
- Study notes: `rtw_rx_fill_rx_status()` and `rtw_rx_addr_match()` are where hardware metadata begins affecting mac80211 semantics and in-driver signal statistics.
