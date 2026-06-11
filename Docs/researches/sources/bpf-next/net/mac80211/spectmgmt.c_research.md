# Research: sources/bpf-next/net/mac80211/spectmgmt.c

Source group: `group-004094-15787e03525f`
Grouped report: `Docs/researches/groups/group-004094-15787e03525f_research.md`

## `sources/bpf-next/net/mac80211/spectmgmt.c`
- Purpose: spectrum-management helpers focused on parsing channel-switch announcements and minimally responding to measurement requests.
- Important symbols/configuration: `ieee80211_parse_ch_switch_ie()` is the main parser, consuming CSA/ECSA/sec-channel-offset/WBCS/bandwidth-indication/mesh CSA elements into `struct ieee80211_csa_ie`. Helpers `wbcs_elem_to_chandef()`, `validate_chandef_by_ht_vht_oper()`, and `validate_chandef_by_6ghz_he_eht_oper()` reconstruct and validate post-switch channel definitions against connection mode/bandwidth limits. `ieee80211_process_measurement_req()` currently refuses measurements via `ieee80211_send_refuse_measurement_request()`.
- Dependencies: cfg80211 chandef/channel validation APIs, mac80211 connection settings, band/mode helpers, and action-frame TX helper `ieee80211_tx_skb()`. It is invoked from RX action handling in `rx.c` for spectrum-management action frames.
- Integration role: turns management IEs into an internally validated operating/AP chandef pair for later channel-switch handling, including mesh-specific CSA metadata and 6 GHz HE/EHT interpretation. It also supplies the minimal standards-facing response path for spectrum measurement requests.
- Risks: channel-switch parsing mixes multiple IE sources and downgrade paths; inconsistency detection is deliberate and disconnect-worthy. The validation logic synthesizes HT/VHT/HE/EHT operation structures from chandef state, so errors here can silently mis-handle 80/160/80+80/320 MHz or 6 GHz transitions. Measurement handling is intentionally incomplete and always refuses, which is compliant enough for now but functionally limited.
- Study notes: focus on how `ieee80211_parse_ch_switch_ie()` prioritizes element sources, builds a conservative initial chandef, then upgrades/downgrades it through capability-aware validation. The 6 GHz path is separate and worth reading independently from the HT/VHT path.
