## `sources/bpf-next/net/mac80211/mlme.c` Chunk 1/2

**Purpose:** Implements much of mac80211 station/client MLME behavior: authentication, association, AP capability negotiation, channel/bandwidth selection, beacon/probe handling, connection monitoring, power save, WMM/QoS, CSA channel switch handling, MLO link management, and TTLM negotiation/advertisement handling.

**Important configuration and exported surface:**
- Module params: `max_nullfunc_tries`, `max_probe_tries`, `beacon_loss_count`, `probe_wait_ms`.
- Timeout constants for auth/assoc/probing/TTLM: `IEEE80211_AUTH_TIMEOUT*`, `IEEE80211_ASSOC_TIMEOUT*`, `IEEE80211_NEG_TTLM_REQ_TIMEOUT`.
- Exported symbols visible here include `ieee80211_chswitch_done`, `ieee80211_beacon_loss`, `ieee80211_connection_loss`, `ieee80211_disconnect`, `ieee80211_ap_probereq_get`, `ieee80211_send_teardown_neg_ttlm`.
- KUnit-visible/exported helpers: `ieee80211_calc_chandef_subchan_offset`, `ieee80211_rearrange_tpe_psd`, `ieee80211_determine_chan_mode`.
- Uses `KUNIT_STATIC_STUB_REDIRECT()` in `ieee80211_connection_loss`.

**Core flows and symbols:**
- Channel/mode negotiation:
  - `ieee80211_determine_ap_chan()` derives AP connection mode/chandef across S1G, 6 GHz HE/EHT/UHR, HT/VHT/HE/EHT/UHR.
  - `ieee80211_determine_chan_mode()` parses BSS IEs, validates required selectors/rates/MCS support, applies regulatory/channel usability downgrades, and returns parsed elems.
  - `ieee80211_config_bw()` tracks AP bandwidth changes from beacons/assoc/action frames and updates link channel request/TPE.
- Capability validation:
  - HT/VHT/HE/EHT checks are split across `ieee80211_verify_sta_ht_mcs_support()`, `ieee80211_verify_sta_vht_mcs_support()`, `ieee80211_verify_peer_he_mcs_support()`, `ieee80211_verify_sta_he_mcs_support()`, `ieee80211_verify_sta_eht_mcs_support()`.
  - Many strict-mode checks are relaxed otherwise to tolerate broken AP advertisements.
- Association frame construction:
  - `ieee80211_send_assoc()` builds assoc/reassoc requests.
  - `ieee80211_add_link_elems()` adds rates, power/channel capabilities, HT/VHT/HE/EHT/UHR/S1G elements, vendor elements, and MLO-related elements.
  - `ieee80211_assoc_add_ml_elem()` builds EHT Multi-Link elements and per-STA profiles.
- Auth/assoc processing:
  - `ieee80211_auth()`, `ieee80211_rx_mgmt_auth()`, `ieee80211_do_assoc()`, `ieee80211_rx_mgmt_assoc_resp()`, `ieee80211_assoc_success()`.
  - Handles SAE, FILS, EPPKE, IEEE8021X auth paths visible in this chunk.
- Beacon/probe/connection monitoring:
  - `ieee80211_rx_mgmt_beacon()` is the central beacon update path.
  - `ieee80211_mgd_probe_ap*()`, `ieee80211_sta_bcn_mon_timer()`, `ieee80211_sta_conn_mon_timer()`, `ieee80211_sta_work()` drive probing and disconnect-on-loss behavior.
- CSA/MLO:
  - `ieee80211_sta_process_chanswitch()` handles CSA from beacons, protected/unprotected action frames, and other-link MLO reports.
  - `ieee80211_mgd_check_cross_link_csa()`, `ieee80211_ml_reconfiguration()`, `ieee80211_ml_reconf_work()` manage cross-link CSA and MLO link removal.
- TTLM:
  - Advertised TTLM: `ieee80211_parse_adv_t2l()`, `ieee80211_process_adv_ttlm()`, `ieee80211_tid_to_link_map_work()`.
  - Negotiated TTLM: `ieee80211_req_neg_ttlm()`, `ieee80211_process_neg_ttlm_req()`, `ieee80211_process_neg_ttlm_res()`, `ieee80211_process_ttlm_teardown()`.
- Power save/QoS:
  - `ieee80211_recalc_ps()`, `ieee80211_dynamic_ps_*`, `ieee80211_sta_wmm_params()`, `ieee80211_mgd_set_link_qos_params()`, TSPEC downgrade logic.

**Dependencies and integration points:**
- Kernel/network headers plus mac80211/cfg80211 APIs: `<net/mac80211.h>`, channel definitions, BSS/IE parsing, regulatory checks.
- Internal mac80211 headers: `ieee80211_i.h`, `driver-ops.h`, `rate.h`, `led.h`, `fils_aead.h`.
- Heavy integration with driver callbacks: `drv_mgd_prepare_tx`, `drv_mgd_complete_tx`, `drv_conf_tx`, `drv_pre_channel_switch`, `drv_channel_switch`, `drv_post_channel_switch`, `drv_can_neg_ttlm`.
- Uses cfg80211 notifications for association, disconnection, channel switch, CAC, MLO link removal, EPCS, CQM, and BSS lifecycle.
- Uses timers/work queues under wiphy locking; many functions assert `lockdep_assert_wiphy()`.

**Risks and edge cases:**
- RCU lifetime is critical: several parsed BSS IE pointers are only valid while RCU is held, and some paths duplicate IEs before leaving RCU.
- Channel/mode downgrades are layered: AP capability, STA capability, regulatory limits, driver flags, and strict mode can all change `conn->mode`/`bw_limit`.
- MLO state is complex: valid/active/dormant/suspended links, per-link BSS state, STA link allocation/activation, cross-link CSA, TTLM, and reconfiguration interact.
- Beacon CRC filtering intentionally skips full processing when selected IEs appear unchanged; bugs here can hide state changes not covered by `care_about_ies`.
- Unprotected CSA action frames are partially honored for quieting TX but not trusted for final switch.
- AP interoperability quirks are explicit: non-strict mode tolerates missing assoc response IEs, bad MCS sets, odd VHT/HE advertisements, hidden SSIDs, and other known broken behavior.
- TTLM validation failures and rejected negotiated TTLM responses can disconnect the station.
- Association cleanup/disassociation resets a large amount of state; omissions would risk stale power-save, MU-MIMO, CSA, TTLM, WMM, link, or cfg80211 state.

**Study notes:**
- Start with `ieee80211_determine_our_sta_mode*()` plus `ieee80211_prep_channel()` to understand how local and AP capabilities become a usable channel request.
- Follow auth/assoc lifecycle through `ieee80211_auth()` → `ieee80211_rx_mgmt_auth()` → `ieee80211_do_assoc()` → `ieee80211_rx_mgmt_assoc_resp()` → `ieee80211_assoc_success()`.
- For runtime maintenance, read `ieee80211_rx_mgmt_beacon()` next; it ties together beacon loss recovery, WMM updates, CSA, bandwidth changes, power constraints, MLO reconfiguration, and TTLM.
- This chunk ends inside `CONFIG_PM` handling, so suspend/quiesce behavior is only partially visible here.
