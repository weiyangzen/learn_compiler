# Research: sources/bpf-next/net/mac80211/he.c

Source group: `group-004090-8b95087357ad`
Grouped report: `Docs/researches/groups/group-004090-8b95087357ad_research.md`

## `sources/bpf-next/net/mac80211/he.c`
Purpose: parses and applies 802.11ax/HE peer capabilities and operation data, plus manages runtime RX OMI bandwidth transitions.

Important symbols/configuration:
- `ieee80211_update_from_he_6ghz_capa()` derives `smps_mode`, max A-MSDU length, aggregate recalculation, and stores `he_6ghz_capa`.
- `ieee80211_he_mcs_disable()` marks all 8 NSS 2-bit fields as `IEEE80211_HE_MCS_NOT_SUPPORTED`.
- `ieee80211_he_mcs_intersection()` intersects local and peer HE RX/TX MCS maps per NSS.
- `_ieee80211_he_cap_ie_to_sta_he_cap()` is the main parser/intersector for HE capabilities, including optional PPE thresholds and 160/80+80 handling.
- `ieee80211_he_cap_ie_to_sta_he_cap()` selects local interface HE capability via `ieee80211_get_he_iftype_cap_vif()`.
- `ieee80211_he_op_ie_to_bss_conf()` and `ieee80211_he_spr_ie_to_bss_conf()` copy HE operation / spatial reuse parameters into `vif->bss_conf`.
- `ieee80211_prepare_rx_omi_bw()` / `ieee80211_finalize_rx_omi_bw()` are exported and implement a two-phase RX OMI bandwidth update protocol.

Dependencies:
- Internal station/link state in `ieee80211_i.h`.
- Rate control via `rate_control_rate_update()`.
- Channel-context recalculation via `ieee80211_recalc_chanctx_min_def()`.
- HE field-size helpers like `ieee80211_he_mcs_nss_size()` and `ieee80211_he_ppe_size()` are assumed external.

Integration role:
- Converts raw HE IEs into `link_sta->pub->he_cap`, `bandwidth`, and `cur_max_bandwidth`.
- 6 GHz capability handling affects both station power-save mode and aggregation sizing.
- OMI functions synchronize station bandwidth state across rate control and channel-context constraints.

Risks:
- Capability parsing silently returns on malformed/truncated lengths; callers need to tolerate absent HE state.
- OMI update APIs require paired usage and invariant maintenance across `rx_omi_bw_tx`, `rx_omi_bw_rx`, and `rx_omi_bw_staging`; violations hit `WARN_ON` and abort updates.
- The NAN/NAN_DATA special cases mean some bandwidth fields are treated differently; misuse outside those assumptions could skew rate logic.

Study notes:
- The 160 MHz and 80+80 MHz paths explicitly clear peer advertized support when unsupported locally, not just the MCS subfields.
- The exported OMI helpers stage asymmetric updates: narrowing updates rate control first, widening updates channel context later in `finalize`.
