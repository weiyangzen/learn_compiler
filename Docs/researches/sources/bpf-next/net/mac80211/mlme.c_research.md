# Research: sources/bpf-next/net/mac80211/mlme.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/net/mac80211/mlme.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/net/mac80211/mlme.c/chunk-a89fa5cfbec4-00001-of-00002_research.md` |
| 2 | 262144-330600 | `Docs/researches/chunks/sources/bpf-next/net/mac80211/mlme.c/chunk-a89fa5cfbec4-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a89fa5cfbec4-00001-of-00002`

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

### Chunk 2: `chunk-a89fa5cfbec4-00002-of-00002`

## `sources/bpf-next/net/mac80211/mlme.c`

This chunk is the managed-station MLME control path for mac80211, covering STA restart/setup, auth/assoc/deauth/disassoc flows, scan completion handling, per-link SMPS setup, MLO link reconfiguration, and EPCS enable/teardown handling. It is state-machine-heavy code that bridges cfg80211 requests, internal `ifmgd`/`link->u.mgd` state, driver notifications, and transmitted management/action frames.

Important symbols and configuration:
- `ieee80211_sta_setup_sdata()`, `ieee80211_mgd_setup_link()`, `ieee80211_mgd_stop()`, `ieee80211_mgd_stop_link()` initialize/cancel timers and `wiphy_work`/hrtimer jobs for managed STA and per-link state.
- `ieee80211_mgd_auth()`, `ieee80211_mgd_assoc()`, `ieee80211_mgd_deauth()`, `ieee80211_mgd_disassoc()` are the main cfg80211-facing MLME request handlers.
- `ieee80211_prep_connection()` is the shared preflight path: validates MLO/non-MLO inputs, allocates/inserts `sta_info`, sets BSSID/basic rates/timing, prepares channels, updates link config, and cancels scans.
- `ieee80211_setup_assoc_link()` and `ieee80211_mgd_get_ap_ht_vht_capa()` derive per-link association state from BSS IEs, DTIM/beacon timing, HT/VHT capability elements, WMM/U-APSD, and SMPS policy.
- `ieee80211_process_ml_reconf_resp()`, `ieee80211_build_ml_reconf_req()`, `ieee80211_mgd_assoc_ml_reconf()` implement 802.11be MLO link add/remove after association.
- `ieee80211_mgd_set_epcs()`, `ieee80211_process_epcs_ena_resp()`, `ieee80211_process_epcs_teardown()` handle protected EHT EPCS negotiation/teardown.
- Feature/flag gates visible here include `NL80211_FEATURE_DYNAMIC_SMPS`, `IEEE80211_VIF_SUPPORTS_UAPSD`, `PS_NULLFUNC_STACK`, `STRICT`, `NEED_DTIM_BEFORE_ASSOC`, `IEEE80211_MLD_CAP_OP_LINK_RECONF_SUPPORT`, and multiple `ASSOC_REQ_DISABLE_*` bits.

Dependencies:
- cfg80211 objects and helpers: `cfg80211_bss`, BSS IE accessors, `cfg80211_*notify`, `cfg80211_mlo_reconf_add_done`, `cfg80211_links_removed`.
- mac80211 station/link internals: `sta_info`, `link_sta_info`, `ieee80211_vif_set_links()`, `ieee80211_prep_channel()`, `ieee80211_assoc_config_link()`, `ieee80211_link_info_change_notify()`, `ieee80211_link_set_associated()`.
- concurrency/lifetime primitives: RCU dereferences for BSS IEs/link state, `lockdep_assert_wiphy()`, `spin_lock_bh()`, timer/workqueue cancellation.
- TX/frame-building infrastructure: SKBs, `ieee80211_tx_skb()`, management header construction, ML element fragmentation, driver TX prep/completion hooks.

Integration role:
- Serves as the kernel-side orchestrator for managed STA connection lifecycle.
- Converts userspace cfg80211 auth/assoc/deauth/disassoc requests into internal state transitions plus 802.11 management frames.
- Keeps per-link MLO state (`valid_links`, `active_links`, `dormant_links`) synchronized across station state, driver-visible vif/link config, and cfg80211 notifications.
- Exports connection-quality notifications (`ieee80211_cqm_rssi_notify()`, `ieee80211_cqm_beacon_loss_notify()`) upward.

Risks and edge cases visible in this chunk:
- State rollback is delicate: `auth_data`, `assoc_data`, `sta_info`, channel reservations, and `valid_links` can be partially updated before later failure paths.
- MLO reconfiguration removes links locally before AP confirmation; bad or inconsistent AP responses trigger full disconnect via `__ieee80211_disconnect()`.
- Many paths rely on exact IE presence/length (`HT_OPERATION`, `VHT_CAPABILITY`, CSA/ECSA, ML/EPCS subelements); malformed or absent elements hard-fail association/reconfiguration.
- Suspend/restart/disconnect races are explicitly worked around earlier in the chunk; this file is managing asynchronous work, timers, and incoming frames concurrently.
- `userspace_selectors` defaults to assuming SAE H2E support when unspecified, which is a compatibility choice worth tracking.
- U-APSD enablement is constrained by both AP capability and driver flags, with a warning path for incompatible `HW_PS_NULLFUNC_STACK`.

Study notes:
- Trace the lifecycle around `ifmgd->auth_data` and `ifmgd->assoc_data`; this chunk uses them as the primary in-flight transaction objects.
- For MLO, follow `assoc_link_id`, `req->ap_mld_addr`, `valid_links/active_links`, and `add_links_data` carefully; the code distinguishes “association-time MLO setup” from “post-association ML reconfiguration.”
- `ieee80211_prep_connection()` is the central helper to understand first; many higher-level flows reduce to deciding whether to call it with `assoc`, `override`, and MLO parameters.
- EPCS support here is only for already-associated MLD stations with per-link `epcs_support`; unsolicited AP notifications are accepted only under narrow conditions.
