# Research: sources/bpf-next/net/mac80211/vht.c

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac80211/vht.c`
- Purpose: VHT capability negotiation and runtime bandwidth/NSS management, with extensions into HE/EHT-derived RX bandwidth decisions.
- Important symbols: `ieee80211_apply_vhtcap_overrides()` applies station-side user masks; `ieee80211_vht_cap_ie_to_sta_vht_cap()` derives peer-effective VHT caps and AMSDU limit; `__ieee80211_sta_cap_rx_bw()`, `_ieee80211_sta_cap_rx_bw()`, `_ieee80211_sta_cur_vht_bw()` compute effective RX/TX bandwidth constraints; `ieee80211_sta_init_nss()` derives NSS from HT/VHT/HE/EHT caps; `__ieee80211_vht_handle_opmode()` processes VHT opmode notifications; `ieee80211_process_mu_groups()` and `ieee80211_update_mu_groups()` maintain MU-MIMO group state.
- Dependencies: uses `ieee80211_i.h` station/link structures, rate control (`rate_control_rate_update()`), channel helpers from util-side code, cfg80211 notifications, and VHT/HE/EHT bitfield definitions from kernel wireless headers.
- Integration role: sits on the association and runtime adaptation path. It translates advertised VHT IEs into `link_sta` state, informs rate control of NSS/BW changes, updates channel constraints, and emits cfg80211 opmode notifications upward.
- Risks: capability intersection logic is subtle; bugs here can overstate peer bandwidth/NSS, causing bad rate selection or invalid chanctx decisions. The file also mixes legacy VHT rules with HE/EHT bandwidth derivation, so cross-generation assumptions deserve scrutiny.
- Study notes: trace three flows: association-time cap parse, steady-state bandwidth computation, and opmode notification handling. The file is named VHT but current logic is really “peer bandwidth capability policy,” including HE/EHT fallbacks.
