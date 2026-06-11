# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/txrx.c

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/txrx.c`
- Purpose: data-plane receive/transmit handling for WCN36xx, including RX descriptor parsing, AMSDU reassembly, survey/rate reporting, TX descriptor construction, and AMPDU session triggering.
- Important symbols/config: `wcn36xx_rate_table` plus `ab_rx_ch_map`; RX path `wcn36xx_rx_skb()`; TX helpers `wcn36xx_set_tx_data()`, `wcn36xx_set_tx_mgmt()`, `wcn36xx_start_tx()`; stats-to-mac80211 translation in `wcn36xx_process_tx_rate()`.
- Dependencies/integration: uses `txrx.h` descriptor layouts, mac80211 RX/TX status APIs, `wcn->amsdu`, station/vif indices learned from SMD config, and DXE submission via `wcn36xx_dxe_tx_frame()`.
- Risks/study notes: descriptor fields are endian-converted manually with `buff_to_be`; the rate table contains many reserved/placeholder 11ac entries, so correctness depends on firmware `rate_id` semantics; `get_vif_by_addr()` is a linear lookup and callers do not visibly null-check its result.
