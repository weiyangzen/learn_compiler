# Research: sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/mac.c

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/mac.c`
- Purpose: mac80211 integration for pureLiFi hardware; defines supported bands/rates, transmit path, RX path, interface management, beacon handling, ACK tracking, and stats exposure.
- Important symbols: `plfxlc_rates`, `plfxlc_channels`, `plfxlc_ops`, `plfxlc_mac_alloc_hw`, `plfxlc_op_tx`, `plfxlc_mac_rx`, `plfxlc_fill_ctrlset`, `plfxlc_filter_ack`, `plfxlc_op_bss_info_changed`.
- Dependencies/integration: depends on `chip.*` for hardware control and `usb.*` for actual I/O; registers with mac80211 via `ieee80211_alloc_hw` and fills `wiphy`/`ieee80211_ops`.
- Risks/study notes: TX path mutates skb head/tailroom aggressively for device alignment rules; ACK matching is queue-based and heuristic; channel band uses `NL80211_BAND_LC`, which is unusual and worth verifying against the target kernel API.
