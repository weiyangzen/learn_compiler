# Research: sources/bpf-next/net/mac80211/eht.c

Source group: `group-004089-a8864c28b162`
Grouped report: `Docs/researches/groups/group-004089-a8864c28b162_research.md`

## `sources/bpf-next/net/mac80211/eht.c`
- Purpose: handles EHT capability parsing into station state and processes EML operation mode notification action frames.
- Important symbols/configuration: `ieee80211_eht_cap_ie_to_sta_eht_cap()` validates/copies EHT fixed fields, MCS/NSS, and PPE thresholds, then updates bandwidth and 2.4 GHz max MPDU/AMSDU state; `ieee80211_rx_eml_op_mode_notif()` validates EMLSR/EMLMR combinations and lengths, fills `ieee80211_eml_params`, and calls `drv_set_eml_op_mode()`.
- Dependencies: HE/EHT capability helpers (`ieee80211_eht_mcs_nss_size()`, `ieee80211_eht_ppe_size()`), cfg80211 iftype extended capabilities, station lookup, and transmit path helper `ieee80211_tx_skb()`.
- Integration role: part of association/capability negotiation for EHT peers and part of protected EHT action-frame receive handling for MLO operation mode changes.
- Risks: capability parsing is length- and bitfield-sensitive and bails out silently on many invalid combinations; EML processing requires link validity and active-link subset checks, so debugging failures should start with `status->link_id`, `active_links`, and peer `eml_capabilities`.
