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
